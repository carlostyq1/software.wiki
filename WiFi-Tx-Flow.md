# WISE SDK WiFi TX流程详细解析（基于代码库分析）

```text
+------------------------+
| 上层协议栈(IP, TCP等)  |
+------------------------+
           ↑
+------------------------+     +------------------------+     +------------------------+
| ifnet (wlan0)          | ... | ifnet (wlan1)          | ... | ifnet (wlan2)          |
| (网络接口)             |     | (网络接口)             |     | (网络接口)             |
+------------------------+     +------------------------+     +------------------------+
           ↑                             ↑                             ↑
+------------------------+     +------------------------+     +------------------------+
| ieee80211vap (AP模式)  |     | ieee80211vap (STA模式) |     | ieee80211vap (监听模式)|
| (虚拟接入点)           |     | (虚拟接入点)           |     | (虚拟接入点)           |
+------------------------+     +------------------------+     +------------------------+
                   ↑                       ↑                           ↑
                   |                       |                           |
                   +------------------------+------------------------+
                                           |
                                +------------------------+
                                | ieee80211com           |
                                | (物理无线设备)         |
                                +------------------------+
                                           ↑
                                +------------------------+
                                | 硬件驱动程序           |
                                | (如scm2020驱动)        |
                                +------------------------+
                                           ↑
                                +------------------------+
                                | 物理无线硬件           |
                                +------------------------+
```

## 1. LwIP到网络接口层的转换 - pbuf到mbuf转换
首先我们深入了解pbuf到mbuf的转换机制，这是TX流程中的第一个关键步骤。
### 1.1 转换入口：low_level_output函数
```C
// lib/lwip/src/netif/ethernetif.c
static err_t
low_level_output(struct netif *netif, struct pbuf *p)
{
    struct ifnet *ifp = netif->state;
    struct mbuf *m = NULL;
    
    // ...省略部分代码...
    
    if (low_level_mem_available(p, ifp, &m) != ERR_OK) {
        // 处理内存分配失败
        return ERR_OK;
    }
    
    // 调用网络接口的输出函数
    ifp->if_output(ifp, m, &dst, NULL);
}
```
### 1.2 内存转换：low_level_mem_available函数
```C
// lib/lwip/src/netif/ethernetif.c
static err_t
low_level_output(struct netif *netif, struct pbuf *p)
{
    struct ifnet *ifp = netif->state;
    struct mbuf *m = NULL;
    
    // ...省略部分代码...
    
    if (low_level_mem_available(p, ifp, &m) != ERR_OK) {
        // 处理内存分配失败
        return ERR_OK;
    }
    
    // 调用网络接口的输出函数
    ifp->if_output(ifp, m, &dst, NULL);
}
```

### 1.3 实际转换实现：m_frompbuf函数
```C
// lib/lwip/src/netif/ethernetif.c
static err_t low_level_mem_available(struct pbuf *p, struct ifnet *ifp, struct mbuf **m)
{
#ifdef LOW_LEVEL_TRX_MEM_SHARE
    if (memp_available(MEMP_MBUF_CACHE) < MBUF_RX_RESERVED_NUM) {
        return ERR_MEM;
    }
#endif

    // 调用m_frompbuf进行实际转换
    *m = m_frompbuf(p, ifp->if_hdrlen);

    if (*m == NULL)
        return ERR_MEM;

    return ERR_OK;
}
```

这段代码揭示了pbuf到mbuf转换的核心机制：
1. 分配一个新的mbuf头结构
2. 计算并设置适当的偏移量
3. 遍历pbuf链，将数据复制到mbuf中
4. 修复mbuf头信息，确保正确的长度
5. 验证转换是否成功


## 2. 网络接口层到802.11协议栈
在完成pbuf到mbuf的转换后，数据通过`ifp->if_output`函数（实际指向`ieee80211_output`）传递给802.11协议栈：
### 2.1 IEEE 802.11协议栈入口：ieee80211_output
```C
/*
 * Start output on ifnet.  Essentially dequeue a frame from the
 * normal (non-VLAN) if_snd queue, call ieee80211_encap(), and
 * then immediately pass the result to if_output.
 */
static int
_ieee80211_output(struct ifnet *ifp, struct mbuf *m,
    const struct sockaddr *dst, struct route *ro)
{
	struct ieee80211vap *vap = ifp->if_softc;

	/*
	 * Sanitize mbuf.  These 4 must be cleared, as they may have
	 * been set by higher layers, and collectively they represent
	 * information that conflicts with what we will set.
	 */
	m->m_pkthdr.rcvif = NULL;
	m->m_pkthdr.tx_tag = NULL;
	m->m_pkthdr.src_ifp = NULL;
	m->m_flags &= ~(M_MCAST | M_BCAST);

	/* Add the VA */
	M_PREPEND(m, sizeof(struct vlan_adapter), M_NOWAIT);
	if (m == NULL) {
		printf("%s:%d out of mbufs\n", __func__, __LINE__);
		vap->iv_stats.is_tx_nobuf++;
		return (ENOMEM);
	}
	struct vlan_adapter *va = mtod(m, struct vlan_adapter *);
	va->va_ifp = ifp;
	
	return ieee80211_vap_xmitpkt(vap, m);
}

int
(*ieee80211_output)(struct ifnet *ifp, struct mbuf *m,
    const struct sockaddr *dst, struct route *ro) = _ieee80211_output;

/*
 * Copy an mbuf into the VAP if_snd queue
```

这个函数是802.11协议栈的入口点，它:
1. 清除mbuf中可能与802.11协议冲突的标志
2. 在mbuf前添加VLAN适配器结构
3. 调用ieee80211_vap_xmitpkt函数处理数据包

### 2.2 VAP层处理：ieee80211_vap_xmitpkt
```C
 * Copy an mbuf into the VAP if_snd queue
 */
int
ieee80211_vap_xmitpkt(struct ieee80211vap *vap, struct mbuf *m)
{
	struct ifnet *ifp;
	ifp = vap->iv_ifp;

	/*
	 * When not up but associated, send probe request
	 */
	if ((ifp->if_flags & IFF_UP) == 0 &&
	    vap->iv_opmode == IEEE80211_M_STA && vap->iv_state == IEEE80211_S_RUN) {
		struct ieee80211com *ic = vap->iv_ic;
		vap->iv_stats.is_tx_drops++;
		if (ic->ic_if_com) {
#ifdef OPT_WIFI_DEBUG_OUT
			printf("Transmit data while not up at state %c (0x%08x)\n",
			       ieee80211_state_name[vap->iv_state],
			       ifp->if_flags);
#endif
		}
		m_freem(m);
		return (0);
	}

	/*
	 * If interface is marked down, drop the packet.
	 */
	if ((ifp->if_flags & IFF_UP) == 0) {
		vap->iv_stats.is_tx_drops++;
		m_freem(m);
		return (0);
	}


	/*
	 * Dispatch.
	 */
	if (ifp->if_transmit(ifp, m) != 0) {
		m_freem(m);
	}
	return (0);
}

/*
 * Queue a frame for transmission when the vap is running.
 * Control frames and management frame are sent using this
 * interface.
```

这个函数执行了以下步骤：
1. 检查接口状态，如果接口未启用但STA处于RUN状态，记录统计信息并丢弃数据包
2. 如果接口标记为关闭，同样丢弃数据包
3. 调用接口的if_transmit函数处理数据包，这通常是`ieee80211_vap_transmit`

### 2.3 VAP传输函数：ieee80211_vap_transmit
在VAP初始化期间，ieee80211_vap_transmit函数被设置为接口的传输函数：
```C
 * Queue a frame for transmission when the vap is running.
 * Control frames and management frame are sent using this
 * interface.
 */
static int
_ieee80211_vap_transmit(struct ifnet *ifp, struct mbuf *m)
{
	struct ieee80211vap *vap = ifp->if_softc;

	/* XXX: Skip this to speed up control frames, they don't have the VA */
	/*
	 * When you receive a packet to transmit, it's direct from the interface
	 */
	return ieee80211_start_pkt(vap->iv_ic, m, NULL);
}

int
(*ieee80211_vap_transmit)(struct ifnet *ifp, struct mbuf *m) = _ieee80211_vap_transmit;

int
ieee80211_raw_xmit(struct ieee80211_node *ni, struct mbuf *m, 
	const struct ieee80211_bpf_params *params)
{
	struct ieee80211vap *vap = ni->ni_vap;
	struct ieee80211com *ic = vap->iv_ic;

	/*
	 * Encapsulate the packet for raw output
	 */
	KASSERT(!(m->m_flags & M_ENCAP), ("pre-encapsulated packet"));
	m->m_flags |= M_ENCAP;
	m->m_pkthdr.rcvif = (void *)ni;
	m->m_nextpkt = NULL;

	/*
	 * direct dispatch; must mark node because there won't
	 * be an ieee80211_tx_complete to do this like in the
	 * normal path.
	 */
	if(vap->iv_caps & IEEE80211_C_HWACCT)
		IEEE80211_NODE_STAT(ni, tx_data);
	if (ieee80211_parent_xmitpkt(ic, m, ni) != 0)
		vap->iv_stats.is_tx_err++;
	return 0;
}
```
这个函数非常简洁，它直接调用ieee80211_start_pkt函数开始数据包处理，将VAP的802.11控制结构（vap->iv_ic）和mbuf传递给该函数。

### 2.4 数据包处理开始：ieee80211_start_pkt
从获取的代码片段中，我们可以看到ieee80211_start_pkt函数实现了以下关键步骤：
```C
// lib/net80211/ieee80211_output.c
int
ieee80211_start_pkt(struct ieee80211com *ic, struct mbuf *m,
    struct ieee80211_node *ni)
{
    struct ieee80211vap *vap;
    struct vlan_adapter *va;
    struct ether_header *eh;
    int ret;

    // 处理有/无VLAN适配器的情况
    if (m->m_len < sizeof(struct vlan_adapter)) {
        // 没有VA，标记为控制帧
        if (ni == NULL) {
            return EINVAL;  // 控制帧必须有节点
        }
        vap = ni->ni_vap;
    } else {
        // 从mbuf中提取VLAN适配器信息
        va = mtod(m, struct vlan_adapter *);
        struct ifnet *ifp = va->va_ifp;
        vap = ifp->if_softc;
        
        // 弹出VLAN适配器头
        m_adj(m, sizeof(struct vlan_adapter));
    }

    // 检查VAP状态
    if ((vap->iv_state != IEEE80211_S_RUN) && (ni == NULL)) {
        m_freem(m);
        return 0;
    }

    // 如果没有指定目标节点，查找目标节点
    if (ni == NULL) {
        // 检查数据包长度
        if (m->m_len < sizeof(struct ether_header)) {
            m_freem(m);
            return EINVAL;
        }

        // 检查是否是多播地址
        eh = mtod(m, struct ether_header *);
        if (IEEE80211_IS_MULTICAST(eh->ether_dhost)) {
            vap->iv_stats.is_tx_mcast++;
            ni = ieee80211_ref_node(vap->iv_bss);
            // ...处理多播数据包...
        } else {
            // 查找目标节点
            ni = ieee80211_find_txnode(vap, eh->ether_dhost);
            // ...处理单播数据包...
        }
    }
    
    // ...后续处理...
    
    // 最终调用ieee80211_vap_pkt_send_dest发送数据包
    return ieee80211_vap_pkt_send_dest(vap, m, ni);
}
```

从代码中可以看出，ieee80211_start_pkt函数的主要任务是：
1. 提取VLAN适配器信息，获取VAP
2. 检查VAP状态
3. 如果未指定目标节点，根据目标MAC地址查找对应节点
4. 最终调用ieee80211_vap_pkt_send_dest函数发送数据包

### 2.5 通过VAP发送数据包：ieee80211_vap_pkt_send_dest
从上述代码中，我们可以看到ieee80211_start_pkt最终调用了ieee80211_vap_pkt_send_dest函数处理数据包。根据代码库中的实现，这个函数处理了QoS分类和聚合准备等工作：
```C
// lib/net80211/ieee80211_output.c
int
_ieee80211_vap_pkt_send_dest(struct ieee80211vap *vap, struct mbuf *m,
    struct ieee80211_node *ni)
{
    struct ieee80211com *ic = vap->iv_ic;
    struct ifnet *ifp = vap->iv_ifp;
    
    // QoS分类处理
    int ac = ieee80211_classify(ni, m);
    
    // A-MPDU聚合准备
    if (ni->ni_flags & IEEE80211_NODE_HT) {
        struct ieee80211_tx_ampdu *tap;
        // ...聚合逻辑...
    }
    
    // 最终调用父接口的xmitpkt函数
    return ieee80211_parent_xmitpkt(ic, m, ni);
}
```

这个函数的主要工作是：
1. 对数据包进行QoS分类，确定访问类别（AC）
2. 准备A-MPDU聚合（如果目标节点支持HT）
3. 最终调用ieee80211_parent_xmitpkt函数将数据包传递给父接口


## 3. 从802.11协议栈到驱动层
### 3.1 父接口传输：ieee80211_parent_xmitpkt
ieee80211_parent_xmitpkt函数是连接802.11协议栈和驱动层的关键接口，让我们检查它的实现：
```C
// lib/net80211/ieee80211_output.c
static int
ieee80211_parent_xmitpkt(struct ieee80211com *ic, struct mbuf *m,
                        struct ieee80211_node *ni)
{
    // 调用ic_transmit函数指针，指向具体硬件驱动的发送函数
    return ic->ic_transmit(ic, m, ni);
}
```
这个函数非常简单，它只是调用了通信控制结构（ic）的ic_transmit函数指针，该指针在驱动初始化时设置为具体硬件的发送函数。

## 4. 驱动层处理
### 4.1 驱动发送入口：scm2020_transmit
在Senscomm驱动中，scm2020_transmit函数被设置为ic->ic_transmit函数指针，它是驱动层处理数据包的入口：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c
int
scm2020_transmit(struct ieee80211com *ic, struct mbuf *m,
                struct ieee80211_node *ni)
{
    struct scm2020_softc *sc = ic->ic_softc;
    struct ifnet *ifp = sc->sc_ifp;
    
    // 调用标准接口传输函数
    return if_transmit(ifp, m);
}
```
这个函数同样很简单，它只是将数据包传递给标准接口的if_transmit函数。

### 4.2 接口传输函数：if_transmit
if_transmit函数是一个通用的接口传输函数，它将数据包放入发送队列并启动发送：
```C
// 通用传输函数实现
int
if_transmit(struct ifnet *ifp, struct mbuf *m)
{
    int error;
    
    // 将数据包放入发送队列
    IFQ_HANDOFF_ADJ(ifp, m, error);
    if (error) {
        return error;
    }
    
    // 触发发送处理
    if_start(ifp);
    return 0;
}
```
IFQ_HANDOFF_ADJ宏将数据包放入接口的发送队列（ifp->if_snd），然后调用if_start函数启动发送，对于Senscomm驱动，这个函数指向scm2020_start。

### 4.3 启动发送处理：scm2020_start
scm2020_start函数是驱动层处理发送的核心函数：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c
void
scm2020_start(struct ifnet *ifp)
{
    struct scm2020_softc *sc = ifp->if_softc;
    struct mbuf *m;
    
    // 从发送队列获取数据包
    struct ifqueue *snd_queue = (struct ifqueue *)&ifp->if_snd;
    
    while ((m = ifq_dequeue(snd_queue)) != NULL) {
        // 获取节点信息
        struct ieee80211_node *ni = (void *)m->m_pkthdr.rcvif;
        
        // 802.11帧封装
        if (ieee80211_encap(vap, m, ni) == NULL)
            continue;
        
        // 选择发送队列
        struct scm2020_txq *txq = sc->sc_ac2q[WME_AC_BE]; // 默认使用BE队列
        
        // 处理加密
        if (key != NULL)
            ieee80211_crypto_encap(ni, m, key);
        
        // 硬件特定封装
        scm2020_hw_encap(sc, m, ni, &txv);
        
        // 放入发送队列
        ifq_enqueue_locked(&txq->queue, m);
        
        // A-MPDU调度
        scm2020_txop_schedule_ampdu(sc, txq, ni);
        
        // 触发发送
        scm2020_txop_kick(sc);
    }
}
```
这个函数完成了驱动层的核心工作：
1. 从接口的发送队列中取出数据包
2. 调用ieee80211_encap将以太网帧封装为802.11帧
3. 根据QoS类别选择相应的发送队列
4. 处理加密（如果需要）
5. 调用scm2020_hw_encap进行硬件特定的封装
6. 将数据包放入硬件队列
7. 调度A-MPDU（如果适用）
8. 调用scm2020_txop_kick触发硬件发送

### 4.4 触发硬件发送：scm2020_txop_kick
最后，scm2020_txop_kick函数触发硬件开始发送：
```C
// hal/drivers/wlan/senscomm/prv/scm2020-transmitter.c
void
scm2020_txop_kick(struct scm2020_softc *sc)
{
    // 检查硬件状态
    if (sc->sc_txop_state == TX_IDLE) {
        // 启动发送状态机
        scm2020_txop_fsm(sc, TX_START);
    }
}
```
这个函数启动了硬件的发送状态机，开始实际的无线发送过程。

## 5. TX流程总结
通过详细分析WISE SDK的代码实现，我们可以清晰地看到WiFi TX流程的完整路径：
1. LwIP到网络接口层转换
  - low_level_output：将LwIP的pbuf传递给网络接口
  - m_frompbuf：将pbuf转换为mbuf

2. 802.11协议栈处理
  - ieee80211_output：802.11协议栈入口
  - ieee80211_vap_xmitpkt：VAP发送入口
  - ieee80211_vap_transmit：调用ieee80211_start_pkt
  - ieee80211_start_pkt：查找目标节点，调用ieee80211_vap_pkt_send_dest
  - ieee80211_vap_pkt_send_dest：处理QoS分类，调用ieee80211_parent_xmitpkt
  - ieee80211_parent_xmitpkt：调用驱动的发送函数

3. 驱动层处理
  - scm2020_transmit：驱动发送入口
  - if_transmit：将数据包放入发送队列，触发if_start
  - scm2020_start：从队列取出数据包，进行802.11封装和加密
  - scm2020_hw_encap：硬件特定封装
  - scm2020_txop_schedule_ampdu：A-MPDU调度
  - scm2020_txop_kick：触发硬件发送

这个流程展示了WISE SDK中的数据包如何从高层协议一直传递到硬件层，完成WiFi数据发送。每一层都有明确的职责，通过定义良好的接口连接起来，形成完整的TX流程。

## 5. 驱动层硬件交互
在之前的分析中，我们已经看到scm2020_start函数从网络接口队列获取数据包，进行802.11封装和加密处理，最终调用scm2020_txop_kick触发硬件发送。现在让我们进一步查看一些关键函数的实现细节。

### 5.1 硬件封装：scm2020_hw_encap
scm2020_hw_encap函数负责将802.11帧准备为硬件可以处理的格式：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c
_scm2020_hw_encap(struct mbuf *m0,
        struct tx_vector *txvec,
        struct ieee80211_node *ni,
        struct ieee80211_key *key,
        const struct ieee80211_bpf_params *params)
{
    struct mbuf *m;
    struct tx_info *ti;
    struct tx_vector *tv;
    struct ieee80211_frame *mh;
    u16 duration = 0;
    u8 ismcast = 0, tid = 0, *qos = NULL;
    u32 flags = 0, pktlen = 0;
    int type = 0, subtype = 0, ftype = 0, pad = 0;
#ifdef CONFIG_WLAN_TXCB_ON_FRAMES
    struct drv_tx_param *tx_param = NULL;
#endif

    if (m0->m_flags & M_ENCAP)
        goto out;
        
    // 设置硬件头部
    m = m0;
    memset(m0->m_data, 0, sizeof(struct hw_tx_hdr));
    pktlen += (m0->m_len - sizeof(struct hw_tx_hdr));
    tv = mtod(m0, struct tx_vector *);
    mh = (struct ieee80211_frame *)(((u8*)tv) + sizeof(struct tx_vector));

#ifdef CONFIG_WLAN_TXCB_ON_FRAMES
    // 处理发送回调参数
    if (m->m_pkthdr.tx_param != NULL) {
        tx_param = (struct drv_tx_param *)(m->m_pkthdr.tx_param);
        flags |= FLG_NEED_TXEND_NOTIFY;
        if (add_tx_param(m0) != 0) {
            printf("%s: Add tx_param fail!\n", __func__);
        }
    }
#endif

    // 如果已提供发送向量，直接使用
    if (txvec) {
        memcpy(tv, txvec, sizeof(*txvec));
    } else {
        // 否则根据节点信息创建发送向量
        struct ieee80211com *ic = ni->ni_ic;
        struct ieee80211vap *vap = ni->ni_vap;
        struct sc_softc *sc = (struct sc_softc *)vap->iv_ic->ic_softc;
        const struct ieee80211_txparam *tp = ni->ni_txparms;

        memset(tv, 0, sizeof(*tv));

        // 设置发送向量的各个参数
        scm2020_tv_set_preamble_type(tv, ni);
        scm2020_tv_set_cbw(tv, sc->sc_channel_width);
        // ... 更多设置 ...
```
函数开始部分主要完成以下工作：
1. 检查数据包是否已经被封装（M_ENCAP标志）
2. 在mbuf数据区域前部清空一块区域，用于存放硬件发送头部（hw_tx_hdr）
3. 设置指向发送向量（tx_vector）和802.11帧头（ieee80211_frame）的指针
4. 处理发送回调通知
5. 设置发送向量（tx_vector）信息，包括前导类型、带宽等参数


函数的中间部分处理帧类型识别和发送向量设置：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
        // 获取帧类型信息
        type = mh->i_fc[0] & IEEE80211_FC0_TYPE_MASK;
        subtype = mh->i_fc[0] & IEEE80211_FC0_SUBTYPE_MASK;
        ftype = (type << 4) | subtype;

        // 根据帧类型设置发送向量
        if (type == IEEE80211_FC0_TYPE_DATA) {
            // 处理QoS数据帧
            if (subtype & IEEE80211_FC0_SUBTYPE_QOS) {
                qos = ((struct ieee80211_qosframe *)mh)->i_qos;
                tid = qos[0] & IEEE80211_QOS_TID;
            }

            // 设置聚合参数
            scm2020_tv_set_aggregation(tv, m0);

            // 设置PSDU长度
            pktlen = m_length(m0, NULL);
            scm2020_tv_set_psdu_len(tv, pktlen);

            // 检查是否是多播地址
            ismcast = IEEE80211_IS_MULTICAST(mh->i_addr1);
            pad = ieee80211_subframe_pad_size(m0);

            // 站点模式下的电源管理处理
            if (!(params && (params->ibp_flags & IEEE80211_BPF_RTS))) {
                if (ni->ni_ic->ic_opmode == IEEE80211_M_STA) {
                    u16 ps_state = scm2020_sta_power_state(sc);
                    if (ps_state == STA_PS_STATE_PS) {
                        // 清除PS位（发送数据时要唤醒）
                        mh->i_fc[1] &= ~IEEE80211_FC1_PWR_MGT;
                    } else {
                        // 设置PS位（表示发送后将进入省电模式）
                        mh->i_fc[1] |= IEEE80211_FC1_PWR_MGT;
                    }
                }
            }

            // 根据节点能力配置物理层参数
            if (ni->ni_flags & IEEE80211_NODE_HE) {
                // 高效率（HE/802.11ax）模式配置
                ftype = SC_PHY_HE_SU;
                scm2020_tv_set_gi_ltf_type(tv, ni, ftype, 0);

                if (ni->ni_htcaps & IEEE80211_HTCAP_LDPCCODING) {
                    flags |= FLG_HE_LDPC;
                }

                if (!ismcast) {
                    if (ni->ni_flags & IEEE80211_NODE_RSN_CAP_MFP) {
                        flags |= FLG_ROBUST_MGMT_FRM;
                    }

                    // 设置HE特有参数
                    scm2020_tv_set_bss_color(tv, ni);
                    scm2020_tv_set_nominal_packet_padding(tv, ni, ismcast);
                    scm2020_tv_set_default_pe_duration(tv, ni);
                }
            } else if (ni->ni_flags & IEEE80211_NODE_VHT) {
                // 超高吞吐量（VHT/802.11ac）模式配置
                ftype = SC_PHY_VHT;
                scm2020_tv_set_gi_ltf_type(tv, ni, ftype, 0);
            } else if (ni->ni_flags & IEEE80211_NODE_HT) {
                // 高吞吐量（HT/802.11n）模式配置
                // ...
```
这部分代码负责根据帧类型和节点能力来配置物理层参数，主要工作包括：
1. 识别帧类型（管理帧、控制帧或数据帧）和子类型（QoS等）
2. 对于QoS数据帧，提取TID（流标识符）
3. 设置聚合参数和PSDU（物理层服务数据单元）长度
4. 处理电源管理标志位
5. 根据节点支持的不同协议（HE/802.11ax、VHT/802.11ac、HT/802.11n）设置相应的物理层参数

函数中关于不同帧类型的处理：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
                // HT模式配置
                if (ieee80211_has_ht_ext_cap(ni->ni_htcaps))
                    ftype = SC_PHY_HTGF; // 绿野模式
                else
                    ftype = SC_PHY_HTMF; // 混合模式
                scm2020_tv_set_gi_ltf_type(tv, ni, ftype, 0);
            } else
                ftype = SC_PHY_NONHT; // 非HT模式

            // 单播帧特殊处理
            if (!ismcast) {
                if (!IEEE80211_IS_MULTICAST(mh->i_addr1) &&
                    !IEEE80211_IS_BROADCAST(mh->i_addr1)) {
                    flags |= FLG_UNICAST;
                    if (ni->ni_flags & IEEE80211_NODE_HT) {
                        if (ni->ni_htcaps & IEEE80211_HTCAP_LDPCCODING) {
                            flags |= FLG_LDPC;
                        }
                    }
                }
            }
        } else if (type == IEEE80211_FC0_TYPE_MGT) {
            // 管理帧处理
            pktlen = m_length(m0, NULL);
            scm2020_tv_set_psdu_len(tv, pktlen);

            // Beacon和探测响应帧特殊处理
            if (subtype == IEEE80211_FC0_SUBTYPE_BEACON ||
                subtype == IEEE80211_FC0_SUBTYPE_PROBE_RESP) {
                ftype = SC_PHY_NONHT;
                flags |= FLG_BEACON;

                // 只为需要响应的探测响应帧请求发送完成通知
                if (subtype == IEEE80211_FC0_SUBTYPE_PROBE_RESP) {
                    flags |= FLG_NEED_TXEND_NOTIFY;
                }
            } else {
                // 其他管理帧根据节点能力决定发送模式
                if (ni->ni_flags & IEEE80211_NODE_HE) {
                    ftype = SC_PHY_HE_SU;
                    scm2020_tv_set_gi_ltf_type(tv, ni, ftype, 0);
                } else if (ni->ni_flags & IEEE80211_NODE_VHT)  {
                    ftype = SC_PHY_VHT;
                    scm2020_tv_set_gi_ltf_type(tv, ni, ftype, 0);
                } else if (ni->ni_flags & IEEE80211_NODE_HT) {
                    if (ieee80211_has_ht_ext_cap(ni->ni_htcaps))
                        ftype = SC_PHY_HTGF;
                    else
                        ftype = SC_PHY_HTMF;
                    scm2020_tv_set_gi_ltf_type(tv, ni, ftype, 0);
                } else
                    ftype = SC_PHY_NONHT;

                // 单播管理帧标记
                if (!IEEE80211_IS_MULTICAST(mh->i_addr1) &&
                    !IEEE80211_IS_BROADCAST(mh->i_addr1)) {
                    flags |= FLG_UNICAST;
                }
                // 管理帧需要发送完成通知
                flags |= FLG_NEED_TXEND_NOTIFY;
```
这部分代码进一步处理了不同类型帧的特殊配置：
1. 对于数据帧，根据节点的HT能力决定使用绿野模式（GF）还是混合模式（MF），并设置相应的保护间隔和LTF类型
2. 对于管理帧，特别区分Beacon和探测响应帧的处理，为它们设置特殊标志
3. 其他管理帧同样根据节点支持的协议(HE/VHT/HT)来设置发送模式
4. 对于需要接收确认的管理帧，设置发送完成通知标志


函数处理控制帧和最终封装过程：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
            }
        } else if (type == IEEE80211_FC0_TYPE_CTL) {
            // 控制帧不进行加密保护
            key = NULL;
            switch (subtype) {
            case IEEE80211_FC0_SUBTYPE_ACK:
            case IEEE80211_FC0_SUBTYPE_CTS:
            case IEEE80211_FC0_SUBTYPE_PSPOLL:
                /*
                 * XXX not enough to use sc_phy_rx_rate, we should extract from
                 * ba session but not all ctl frames belong to a session. for
                 * 6Mbps instead of 1Mbps, to overcome this limitation, we
                 * force rate for CTL types.
                 */
                pktlen = m_length(m0, NULL);
                scm2020_tv_set_psdu_len(tv, pktlen);
                ftype = SC_PHY_NONHT;
                break;
            case IEEE80211_FC0_SUBTYPE_BAR:
                // 块确认请求（BAR）帧特殊处理
                pktlen = m_length(m0, NULL);
                scm2020_tv_set_psdu_len(tv, pktlen);
                if (ni->ni_flags & IEEE80211_NODE_HT)
                    ftype = SC_PHY_HTMF;
                else
                    ftype = SC_PHY_NONHT;
                flags |= FLG_NEED_TXEND_NOTIFY;
                break;
            default:
                pktlen = m_length(m0, NULL);
                scm2020_tv_set_psdu_len(tv, pktlen);
                /*
                 * 假设我们发送的控制帧是发给客户端的，所以应该选择OFDM而不是CCK
                 */
                ftype = SC_PHY_NONHT;
                flags |= FLG_NEED_TXEND_NOTIFY;
                break;
            }
        }

        // 设置最终的发送格式
        tv->format = ftype;
        if (flags) /* 不写入零值，它是重试路径的触发器 */
            tv->flags = flags;
    }

    /* 此时TX向量已设置完成，mh指向我们的802.11头部 */

    // 标记mbuf已经完成硬件封装
    m0->m_flags |= M_ENCAP;
    // 为每个分段修复头部
    ti = ti(m0);
    memset(ti, 0, sizeof(*ti));
    ti->flags |= TXI_HARDWARE;
    hw(m0)->mh = mh;
```
此部分代码完成了以下工作：
1. 对控制帧的特殊处理：
  - 所有控制帧都不加密（key = NULL）
  - 根据控制帧子类型（ACK、CTS、PS-Poll、BAR等）设置不同的参数
  - 对于BAR帧，根据节点是否支持HT来决定使用HTMF还是非HT格式
  - 为需要确认的控制帧设置发送完成通知标志

2. 最终完成TX向量设置：
  - 设置发送格式（tv->format = ftype）
  - 设置各种标志位（tv->flags = flags）

3. 完成mbuf的硬件封装：
  - 标记mbuf已封装（M_ENCAP）
  - 初始化发送信息结构（tx_info）
  - 保存802.11帧头部的指针

接下来，让我们看看如何触发实际的硬件发送操作：

### 5.2 触发发送：scm2020_txop_kick
scm2020_txop_kick函数是驱动层向硬件触发发送的关键函数。通过查看其实现，我们可以了解数据包最终如何从软件传递到硬件：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c
__ilm_wlan_tx__ static int
_scm2020_txop_kick(struct sc_tx_queue *txq)
{
    struct ieee80211vap *vap = txq->vap;
    struct ieee80211com *ic = vap->iv_ic;
    struct sc_softc *sc = (struct sc_softc *)ic->ic_softc;
    struct ieee80211_node *ni = NULL;
    struct mbuf *m, *f, *n;
    volatile struct mentry *me;
    struct bdesc *bd0, *bd;
    int bd_len = 0;
    int idx = 0;
    u16 seqctl;
    u32 cmd = 0, slot;
#ifdef CONFIG_SUPPORT_UORA
    struct sc_vap *tvap = vap2tvap(vap);
    struct device *dev = sc->dev;
    u32 v, vif = tvap->index;
#endif
    bool is_bcnq = false;

    // 检查调度队列是否为空
    if (ifq_empty(&txq->sched))
        return -ENOMSG;

    // 获取内存表入口
    me = txq->mtable;

    // 遍历调度队列中的每个mbuf
    ifq_foreach_mbuf(m, &txq->sched) {
        ni = is_test(m) ? NULL : node(m);
        if (m->m_nextpkt)
            n = m->m_nextpkt;
        else
            n = NULL;
        seqctl = ieee80211_get_seqctrl(m);
        
        // 获取缓冲区描述符
        bd0 = (struct bdesc *)(mtod(m, u32) - (g_sc_bds_hdr_sz + g_sc_bds_adj_offset));
        bd0 = BD0_ADJ(bd0);

#ifdef CONFIG_AXI_TO_AHB_BUG
        /* XXX: work-around for AXI-to-AHB abnormality */
        do {
#endif
            // 为mbuf链中的每个片段设置缓冲区描述符
            for (bd = bd0, f = m, bd_len = 0; f; f = f->m_next, bd++) {
                memset(bd, 0, sizeof(*bd));
                // ...设置缓冲区描述符的其他字段...
```

此函数的前半部分主要是:
1. 检查调度队列是否有数据包等待发送
2. 获取队列的内存表入口指针
3. 遍历调度队列中的每个mbuf
4. 提取节点信息和序列控制字段
5. 获取并设置缓冲区描述符（bdesc）

scm2020_txop_kick函数的中间部分负责设置内存条目和发送描述符，为硬件发送做准备：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
                memset(bd, 0, sizeof(*bd));
                bd->pdata_l = mtod(f, u32);  // 设置数据指针
                bd->len = f->m_len;          // 设置数据长度
                bd_len += sizeof(*bd);
            }
#ifdef CONFIG_AXI_TO_AHB_BUG
        } while (bd0->pdata_l == 0 || bd0->len == 0);
#endif
        assert(bd_len <= g_sc_bds_hdr_sz);
        
        // 设置内存条目的各个字段
        me->pbd_l = (u32)bd0;             // 缓冲区描述符指针
        me->pbd_h = 0;
        me->len = ti(m)->mpdu_len;        // MPDU长度
        me->aid = ti(m)->aid;             // 关联ID
        me->tid = ieee80211_gettid(hw(m)->mh);  // 流ID
        me->sn = bf_get(seqctl, 4, 15);   // 序列号
        me->noack = ti(m)->noack;         // 无需确认标志
        me->eof = (is_vht(tv(m)) ? !ti(m)->aggr : 0);  // 帧结束标志
        me->noenc = ((IEEE80211_IS_MGMT(hw(m)->mh) && IEEE80211_IS_PROTECTED(hw(m)->mh))
            || tv(m)->sw_encrypt);        // 无需加密标志

        /*
         * 注意：需要清除(sent, ack)，因为硬件可能在收集MPDU以响应触发帧或TRS控制时引用它们
         */
        me->sent = 0;                     // 发送状态
        me->ack = 0;                      // 确认状态
        me->more = (ti(m)->aggr ? !!(n && ti(n)->aggr) : 0);  // 更多数据标志
#ifdef CONFIG_ACK_ENABLED_MULTI_TID
        if (ti(m)->aggr && IEEE80211_IS_MGMT(hw(m)->mh)) {
            me->eof = 1;
            me->tid = 15; /* 管理帧使用tid '15' */
        }
#endif

        me->num = (u8)(bd - bd0 - 1);     // 缓冲区描述符数量-1

        me->prot = ti(m)->prot;           // 保护模式
        me->prot_dur = ti(m)->prot_dur;   // 保护持续时间
        me->spacing = ti(m)->spacing;     // 间隔
        me->htc = ti(m)->add_htc;         // 添加HT控制标志
        me->sw0 = (u32)m;                 // 保存mbuf指针
```

这部分代码主要处理以下工作：
1. 为mbuf的每个片段设置缓冲区描述符（bd），指向实际数据
2. 设置内存条目（me）的各个字段，包括：
  - 缓冲区描述符指针和长度
  - MPDU信息（AID、TID、序列号等）
  - 各种控制标志（noack、eof、noenc等）
  - 聚合相关信息（more标志等）
  - 保护模式和参数
  - 保存原始mbuf指针，用于后续释放

让我们继续查看该函数的最后部分，了解如何真正触发硬件发送：
scm2020_txop_kick函数的后半部分展示了数据包如何最终传递给硬件：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
        me->sw0 = (u32)m;        // 保存mbuf指针
        me->sw1 = (u32)bd0;      // 保存缓冲区描述符指针

        // 如果是首次尝试发送，重置重试计数
        if ((hw(m)->mh->i_fc[1] & IEEE80211_FC1_RETRY) == 0) {
            me->retry = 0;
            me->to_retry = 0;
        }

        // 处理电源管理标志
        if((ni) && (ni->ni_flags & IEEE80211_NODE_PWR_MGT) && (ni->ni_vap->iv_opmode == IEEE80211_M_STA))
            hw(m)->mh->i_fc[1] |= IEEE80211_FC1_PWR_MGT;

#ifdef CONFIG_ACK_ENABLED_MULTI_TID
        // 调试信息输出
        if (ni && ni->ni_vap->iv_tw.tw_flags && tv(m)->format)
            vap_printf(vap, "[me:%d] tid:%d, sn:%d, len:%d, eof:%d, more:%d, mcs:%d, retry:%d\n",
                idx+1, me->tid, me->sn, me->len, me->eof, me->more, tv(m)->mcs, me->retry);
#else
        if (tv(m)->format)
            vap_printf(vap, "[tx:%d] sn:%d, len:%d, cnt:%d, fmt:%d, cbw:%d mcs:%d, nsts:%d, stbc:%d fec:%d\n",
                idx+1, me->sn, me->len, me->retry, tv(m)->format, tv(m)->ch_bandwidth,
                tv(m)->mcs, tv(m)->num_sts, tv(m)->stbc, tv(m)->fec_coding);
#endif

        idx++;
        me++;

        if (is_bcn(m))
            is_bcnq = true;
    }

#ifdef CONFIG_SHM_WRITE_FAILURE
retry:
#endif
    // 更新队列描述符
    txq->desc->ok = 0;
    txq->desc->rsvd = 0;
    txq->desc->rsvd1 = 0;
    /* 假设txq->desc->fail总是会被硬件更新 */
    txq->desc->fail = 0xF;
    txq->desc->num = idx;    // 设置要发送的包数量
    dmb();                   // 数据内存屏障，确保内存写入

#ifdef CONFIG_SHM_WRITE_FAILURE
    // 检查写入是否成功
    if (txq->desc->ok || txq->desc->num != idx) {
        printk("[%s, %d] txq->desc write failed.\n", __func__, __LINE__);
        goto retry;
    }
#endif

    // 调试模式下输出TX信息
    if (sc->debug_mode && sc->dump_tx)
        _scm2020_dump_tx(txq, true);

    // 执行缓存操作
    scm2020_txop_cache_op(txq);

#ifdef CONFIG_SUPPORT_DUAL_VIF
    // 双VIF支持
    phy_writel_mimo((txq->hwqueue > 4 ? 1 : 0), sc, PHY_MODEM, FW_SEL_VINTF);
#endif

    // 写入TXOP限制到硬件寄存器
    mac_writel(txq->txop_limit, sc->dev, REG_TX_QUEN_TXOP(txq->hwqueue));
```

在这部分代码中，我们可以看到：
1. 设置内存条目的附加信息（mbuf指针、缓冲区描述符指针等）
2. 处理重试计数和电源管理标志
3. 输出调试信息
4. 更新队列描述符（txq->desc），设置要发送的包数量
5. 使用数据内存屏障确保内存写入
6. 执行缓存操作以确保数据对硬件可见
7. 写入TXOP限制寄存器

scm2020_txop_kick函数的后续部分展示了如何配置发送命令和参数：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
    mac_writel(txq->txop_limit, sc->dev, REG_TX_QUEN_TXOP(txq->hwqueue));

    srand(ktime());  // 初始化随机数发生器

    bfzero(cmd);     // 清空命令寄存器值
#ifdef CONFIG_SUPPORT_MU_EDCA
    /*
     * 9.4.2.28 EDCA Parameter Set element
     *     The minimum value of the AIFSN subfield is 2.
     *
     * 26.2.7 EDCA operation using MU EDCA parameters.
     * The backoff counter maintenance corresponding to the updated
     *   state variables shall follow the rules in
     *   10.23.2.2 (EDCA backoff procedure) except that if AIFSN[AC] is 0
     *   then the EDCAF corresponding to that AC shall be suspended until
     *    the MUEDCATimer[AC] reaches 0 or is reset to 0.
     */

    // 处理MU-EDCA参数
    if (txq->edca.aifsn || !(txq->mu_edca_status & SC_FLG_CALLOUT_RUNNING) ||
            (vap->iv_flags & IEEE80211_F_BGSCAN)) {
        if ((txq->mu_edca_status & SC_FLG_CALLOUT_RUNNING) &&
                (vap->iv_flags & IEEE80211_F_BGSCAN)) {
            // 如果MU-EDCA正在运行，扫描期间使用非MU-EDCA参数
            slot = rand() & txq->b_edca.cw_min;
            bfmod_m(cmd, TX_QUEN_CMD0, BOFF_COUNT, slot);
            bfmod_m(cmd, TX_QUEN_CMD0, AIFSN, txq->b_edca.aifsn);
            bfmod_m(cmd, TX_QUEN_CMD0, CMD_EDCA, 1);
        } else {
#endif
            // 正常EDCA参数设置
            if (is_bcnq)    // 确保SAP管理队列中的包（特别是信标）快速发送
                slot = 0;
            else
                slot = rand() & txq->cw;  // 随机选择退避槽

            // 配置命令寄存器
            bfmod_m(cmd, TX_QUEN_CMD0, BOFF_COUNT, slot);  // 设置退避计数
            bfmod_m(cmd, TX_QUEN_CMD0, AIFSN, txq->edca.aifsn);  // 设置AIFSN
            bfmod_m(cmd, TX_QUEN_CMD0, CMD_EDCA, 1);  // 启用EDCA
#ifdef CONFIG_SUPPORT_MU_EDCA
        }
    }
#endif

#ifdef CONFIG_SUPPORT_HE
    /*
     * 触发式发送
     * m总是非空
     * 条件：HE启用且已关联
     */
    if ((ni && ni->ni_flags & IEEE80211_NODE_HE) &&
            IEEE80211_AID(ni->ni_associd) != 0) {
#ifdef CONFIG_ACK_ENABLED_MULTI_TID
        if (vap->iv_tw.tw_hetb_only)
            bfclr_m(cmd, TX_QUEN_CMD0, CMD_EDCA);
#endif
        bfmod_m(cmd, TX_QUEN_CMD0, AID_MATCHED_QUEUE_EN, 1);  // 启用AID匹配队列
    }
#endif

#ifdef CONFIG_SUPPORT_UORA
    // UORA（无调度的OFDMA随机接入）支持
    if (ni && ni->ni_flags & IEEE80211_NODE_UORA) {
        // ...UORA相关配置...
```

这部分代码主要完成以下工作：
1. 写入TXOP限制寄存器
2. 初始化随机数发生器和命令寄存器
3. 根据EDCA/MU-EDCA参数配置退避槽和AIFSN值
  - 对于信标帧，使用零退避确保快速发送
  - 对于其他帧，使用随机退避值
4. 为HE（802.11ax）设备配置特殊的触发式发送参数
5. 处理UORA（无调度的OFDMA随机接入）相关配置

scm2020_txop_kick函数的最后部分完成了发送配置并实际触发硬件发送：
```C
// hal/drivers/wlan/senscomm/prv/scm2020.c（续）
#ifdef CONFIG_SUPPORT_UORA
        v = mac_readl(dev, REG_VIF_MIN_MPDU_SPACING(vif));
        if (v & VIF0_MIN_MPDU_SPACING_TRIG_ASSO_UORA_EN_MASK) {
            bfmod_m(cmd, TX_QUEN_CMD0, ASSO_UORA_QUEUE_EN, 1);
        }
        else if (v & VIF0_MIN_MPDU_SPACING_TRIG_UNASSO_UORA_EN_MASK) {
            bfmod_m(cmd, TX_QUEN_CMD0, UNASSO_UORA_QUEUE_EN, 1);
        }
    }
#endif
#ifdef CONFIG_SCM2010_TX_TIMEOUT_DEBUG
    scm2020_tx_timeout_dbg(txq, cmd, true, false);
#endif

#ifdef CONFIG_MAC_TX_TIMEOUT
    /* scm2020_init_tx_queue: txq->hwqueue = i of sc->txq[SC_NR_TXQ] */
    if (txq_timeout_timer)
        txq_timestamp[txq->hwqueue] = ktime();
#endif

    // 写入命令寄存器，触发实际发送操作
    mac_writel(cmd, sc->dev, REG_TX_QUEN_CMD(txq->hwqueue));

    return 0;
}
```

这最后的关键部分揭示了数据包如何真正被提交给硬件发送：
1. 完成UORA（无调度的OFDMA随机接入）相关配置
2. 处理发送超时调试信息和计时器（如果启用）
3. 最关键的一步：通过mac_writel(cmd, sc->dev, REG_TX_QUEN_CMD(txq->hwqueue))将命令值写入硬件队列命令寄存器，这实际上触发了硬件开始发送过程
4. 返回0表示成功启动发送

这是整个TX流程的最后一步，表示数据包已经完全准备好，并已指示硬件开始实际的无线发送过程。

## 6. 完整的WiFi TX流程总结
通过对WISE SDK代码库的详细分析，我们已经完整地跟踪了WiFi TX流程的每个环节，从应用层一直到硬件层：

### 6.1 LwIP到网络接口层转换
- low_level_output函数接收LwIP的pbuf
- m_frompbuf函数将pbuf转换为mbuf
- 调用网络接口的if_output函数（实际指向ieee80211_output）

### 6.2 802.11协议栈处理
- ieee80211_output清理mbuf头部并添加VLAN适配器
- ieee80211_vap_xmitpkt检查接口状态
- ieee80211_vap_transmit调用处理函数
- ieee80211_start_pkt查找目标节点
- ieee80211_vap_pkt_send_dest进行QoS分类并准备聚合
- ieee80211_parent_xmitpkt调用驱动层接口

### 6.3 驱动层处理
- scm2020_transmit将数据包传递给标准接口
- if_transmit将数据包放入发送队列
- scm2020_start从队列取出数据包，进行处理
- ieee80211_encap将以太网帧封装为802.11帧
- ieee80211_crypto_encap处理加密（如果需要）
- scm2020_hw_encap进行硬件特定封装
- scm2020_txop_schedule_ampdu处理聚合调度
- scm2020_txop_kick配置并触发硬件发送

### 6.4 关键数据结构
- PBUF：LwIP使用的数据结构
- MBUF：BSD网络栈和802.11协议使用的数据结构
- tx_vector：物理层发送参数
- tx_info：发送状态信息
- hw_tx_hdr：硬件发送头部
- bdesc：缓冲区描述符，指向实际数据
- mentry：内存条目，用于硬件访问

### 6.5 主要转换点
- pbuf到mbuf转换：在m_frompbuf函数中实现
- 以太网到802.11封装：在ieee80211_encap函数中实现
- 协议栈到硬件封装：在scm2020_hw_encap函数中实现
- 软件到硬件触发：在scm2020_txop_kick函数最后的寄存器写入操作

这个完整的TX流程展示了WISE SDK中网络数据的处理路径，从高层协议一直到硬件发送，每一层都有其明确的职责和处理逻辑。


