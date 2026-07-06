# AIPeipaoCompanion\.tsx

```TypeScript
import { useState, useRef, useEffect } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import {
  MessageSquare,
  Sparkles,
  Bell,
  TrendingUp,
  CheckSquare,
  Square,
  Flame,
  User,
  X,
  ChevronRight,
  Send,
  HelpCircle,
  Activity,
  Eye,
  BookOpen,
  Award,
  Zap,
  RotateCcw,
  Compass,
  Settings,
  Briefcase,
  AlertCircle,
  CheckCircle,
  Info,
  Layers,
  ArrowRight
} from 'lucide-react';

interface AIPeipaoCompanionProps {
  currentView?: string;
}

interface Message {
  id: string;
  sender: 'user' | 'ai';
  text: string;
  time: string;
}

export default function AIPeipaoCompanion({ currentView = 'landing' }: AIPeipaoCompanionProps) {
  // Toggle states
  const [isOpen, setIsOpen] = useState(false);
  const [activeTab, setActiveTab] = useState<'chat' | 'push' | 'progress'>('push');
  
  // Notification badge logic
  const [unreadCount, setUnreadCount] = useState(2);

  // Local Toast notification
  const [toastMessage, setToastMessage] = useState<string | null>(null);

  const showToast = (msg: string) => {
    setToastMessage(msg);
    setTimeout(() => {
      setToastMessage(null);
    }, 3000);
  };
  
  // Chat States
  const [chatInput, setChatInput] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const [messages, setMessages] = useState<Message[]>([
    {
      id: 'msg-1',
      sender: 'ai',
      text: '你好！我是你的 7x24h AI 陪跑增长教练。不论是关于小红书限流、抖音短视频黄金5秒钩子起手，还是公众号一源多发的美学排版，我都会随时为你提供实操解答。今天有什么我可以帮你的吗？',
      time: '上午 09:41'
    }
  ]);

  const messagesEndRef = useRef<HTMLDivElement>(null);

  // Auto scroll chat to bottom
  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages, isTyping]);

  // Preset FAQs with rich, professional, actionable expert answers
  const PRESET_FAQS = [
    {
      q: '如何突破小红书的新号限流问题？',
      short: '突破小红书限流',
      a: '小红书新号限流或播放量卡在 100-200 左右，通常属于“初始风控/账号冷启动期”。请按以下实操策略破局：\n\n1. **杜绝极限敏感词**：净化文案（例如将“天花板、第一、最”改为“标杆、优选、诚意推荐”）。使用我们的一键安全预审功能完成文案无感去敏。\n2. **提高首图交互率**：使用 3:4 竖屏高清大图，封面突出高反差冷淡风或情绪对比，并叠加文字标签，大幅提升点击率 (CTR)。\n3. **完播率与互动钩子**：在笔记正文尾部添加情绪痛点：“懂品质的姐妹私我噢！”或提出引发讨论的问题：“几百块聚酯纤维和桑蚕丝，你更愿意穿哪个见客？”，引导评论互动。\n4. **保持一源多用垂直度**：千万不要频繁更换主攻类目，新号前 5 条内容务必牢牢锁定『高智感职场穿搭』垂直标签，积累账号标签权重。'
    },
    {
      q: '如何将重磅真丝衬衫写出高级老钱风？',
      short: '高级老钱风文案',
      a: '撰写老钱风 (Quiet Luxury) 真丝文案，核心在于“去广告化，重细节和专业知识，用隐忍、冷淡的笔调传递昂贵感”：\n\n- **禁用夸张词汇**：不用“爆款、全网最火、高级到哭”。\n- **主攻材质细节**：用微距镜头般的笔触描写真丝光泽。例如：“100%天然桑蚕丝，在清晨冷调光线下自带波动的哑光绸面，不扎眼，但看一眼就移不开视线。”\n- **构筑应用场景**：将其与高价值的时间、空间和行为绑定。例如：“给需要气场的每个星期一高管周会，或者下班后无需更换、直接推门入座的法式商务晚宴。”\n- **反差式痛点痛击**：对比娇贵与实用性。如：“很多人偏爱它的微光，却害怕它的娇贵易起皱。我们采用科技级『微免烫』抗皱工艺，让你穿出底气，且无需分心伺候衣服。”'
    },
    {
      q: '新号刚起盘，前5条作品怎样发布最容易火？',
      short: '新号起盘火爆技巧',
      a: '矩阵账号起步期，头5条作品具有最高的系统推荐权重。请严格按照以下黄金步骤推进：\n\n- **第 1 条：痛点揭秘/降维打击**。例如《为什么你穿几千的衣服还是觉得廉价？外贸主理人揭秘面料真相》，击中审美痛点，形成高完播率。\n- **第 2 条：场景化多方案穿搭指南**。例如《资深白领周一到周五不费力的高智感通勤搭配方案》，提供极致干货，引发疯狂收藏。\n- **第 3 条：专利/黑科技高能测评**。例如模特单手大力拧干真丝衣服、立刻铺平还原。突出黑科技『微免烫桑蚕丝』，建立权威壁垒，引发疯狂转发。\n- **第 4 条：工厂原单供给链实力背书**。例如主理人出镜讲述《专柜2k+的真丝，在我们的源头自营工厂，到底多少能拿？》，撕去溢价包装，引流私域。\n- **第 5 条：高赞单品高潮爆发**。集合前4期最火单品的一键整合，承接流量转化为精准订单。'
    },
    {
      q: '一键多渠道分发后，如何承接流量，快速导入私域？',
      short: '公域向私域高转化',
      a: '通过 GrowthPulse 一键矩阵分发到各大平台后，承接与转化闭环是成败的关键：\n\n1. **小红书承接**：在置顶评论中发布暗示性导流语：“首发同款详情与研发图包，可以看主页或私聊敏敏哦”。设置小红书群聊功能，引流至粉丝群。\n2. **抖音/视频号承接**：利用视频左下角的商品卡片或组件，提供“工厂直接供给专享券”。在背景主页封面放上自营品牌的微信号指引，用“福利官”身份承接。\n3. **公众号/朋友圈私域直连**：公众号文末直接提供自营工厂客服的微信二维码。朋友圈内容直接用“评论区自留微信号/点击首条评论可加”形式引导私信，提供 1对1 专家咨询。'
    }
  ];

  // Daily Intelligence Data (每日推送信息)
  const [competitorInsights] = useState([
    {
      id: 'comp-1',
      account: '老钱风真丝美学馆 (小红书竞品)',
      action: '发布了「墨水泼向白衬衫，一秒冲洗净」防污防褶实测短视频',
      metrics: '点赞 2.1w | 转发 5000+ (爆款动作)',
      tip: '视频抓住了真丝“怕脏、难洗”的白领痛点。建议你在明天将「微免烫易打理」的核心抗褶测试进行视频混剪，并在文案中嵌入“差旅无忧”卖点。'
    },
    {
      id: 'comp-2',
      account: '高管通勤搭配师 (抖音竞品)',
      action: '开展「资深主管周一气场周会怎么穿」专场直播',
      metrics: '实时在线 3000+ | 直播间秒杀 800+ 件真丝衬衫',
      tip: '其直播核心卖点是“高级感人设和不紧绷的体面”。建议明天推送的五路一源文案中，重点强化“剪裁利落垂坠，不紧绷有骨架”的物理卖点。'
    }
  ]);

  const [industryTrends] = useState([
    {
      id: 'trend-1',
      topic: '“高智感冷淡风”、“知识分子穿搭”搜索热度',
      metric: '周环比飙升 +41.2%',
      platform: '小红书、微博、知乎',
      suggestion: '建议在当前小红书和公众号的发布主标题中，高频带入【高智感冷淡风】、【知识分子风】标签，承接公域暴涨的免费搜推流量。'
    },
    {
      id: 'trend-2',
      topic: '“易打理/免熨烫真丝衣物”一二线城市白领关注度',
      metric: '月度搜索量增长 35%',
      platform: '天猫、京东、抖音电商',
      suggestion: '该数据证明“好质感且懒人化”是未来趋势。建议重点放大『微免烫桑蚕丝』抗皱技术企划书的文档背书，将其置于分发方案醒目处。'
    }
  ]);

  // Daily Action Checklist & Progress state
  const [tasks, setTasks] = useState([
    { id: 'task-1', text: '一键净化『微免烫重磅真丝』文案中可能存在的极限词/敏感词', completed: true, points: 30 },
    { id: 'task-2', text: '对当前素材进行媒介优化：调整滤镜为「高智冷调」并生成水印', completed: false, points: 35 },
    { id: 'task-3', text: '完成五路一源一键智能分发（小红书、抖音、视频号、公众号、朋友圈）', completed: false, points: 35 }
  ]);

  const [showCelebration, setShowCelebration] = useState(false);

  // Calculate task completion progress
  const completedPoints = tasks.filter(t => t.completed).reduce((sum, t) => sum + t.points, 0);
  const totalPoints = 100;

  const handleToggleTask = (id: string) => {
    const updatedTasks = tasks.map(t => {
      if (t.id === id) {
        return { ...t, completed: !t.completed };
      }
      return t;
    });
    setTasks(updatedTasks);

    const allDone = updatedTasks.every(t => t.completed);
    if (allDone) {
      setShowCelebration(true);
      setTimeout(() => setShowCelebration(false), 5000);
    }
  };

  // Coaching Progress Stats
  const [coachingStats] = useState({
    level: 'Lv.4 资深操盘手',
    exp: '4,150 / 6,000',
    totalViews: '24.8w+',
    ctrAverage: '9.8%',
    leadsGenerated: '382 人 (已入私域)',
    todayBonus: '+15.5% (今日完成曝光加成)'
  });

  const [coachingLogs] = useState([
    { time: '10分钟前', log: 'AI 自动扫描全网真丝穿搭最新爆款动作，生成今日『竞品情报推送』。' },
    { time: '2小时前', log: '您的小红书「职场白月光」文案合规指数升级为 A 级。' },
    { time: '昨天', log: '完成一源多渠道一键分发，微信视频号在同城推荐中获得 1.2w 曝光。' },
  ]);

  // Handle send message in chat
  const handleSendMessage = (customText?: string) => {
    const queryText = customText || chatInput;
    if (!queryText.trim()) return;

    // Add user message
    const userMsg: Message = {
      id: `user-${Date.now()}`,
      sender: 'user',
      text: queryText,
      time: '刚刚'
    };

    setMessages(prev => [...prev, userMsg]);
    if (!customText) setChatInput('');
    setIsTyping(true);

    // Auto find if query matches any FAQ answer, else generate a standard intelligent response
    const matchedFaq = PRESET_FAQS.find(faq => 
      queryText.includes(faq.short) || 
      queryText.toLowerCase().includes(faq.q.toLowerCase()) ||
      queryText.includes(faq.q.substring(0, 10))
    );

    const responseText = matchedFaq 
      ? matchedFaq.a 
      : `感谢提问！关于“${queryText}”，这是我的 7x24h 智能实操建议：\n\n1. **矩阵多点对齐**：建议先在「大纲提炼」中对齐这一特定痛点，然后生成对应平台的文案。\n2. **内容差异化**：切忌多渠道发布一成不变的内容，抖音重节奏，小红书重情绪。在后台中使用我们的『一源多用一键换能』功能能够完美匹配该特质。\n3. **落地步骤**：可以将其设置为今日的自定义待办任务。如果您遇到任何格式或合规词问题，可以点击右侧合规净化或随时询问我！`;

    // Simulate natural response lag
    setTimeout(() => {
      setIsTyping(false);
      setMessages(prev => [
        ...prev,
        {
          id: `ai-${Date.now()}`,
          sender: 'ai',
          text: responseText,
          time: '刚刚'
        }
      ]);
    }, 1500);
  };

  const handleOpenCompanion = () => {
    setIsOpen(true);
    setUnreadCount(0); // Clear badge
  };

  return (
    <>
      {/* SUCCESS TOAST MESSAGE */}
      <AnimatePresence>
        {toastMessage && (
          <motion.div 
            initial={{ opacity: 0, y: -20, x: '-50%' }}
            animate={{ opacity: 1, y: 0, x: '-50%' }}
            exit={{ opacity: 0, y: -20, x: '-50%' }}
            className="fixed top-6 left-1/2 -translate-x-1/2 z-[9999] bg-[#0f172a] text-white px-5 py-3 rounded-2xl shadow-xl flex items-center gap-2.5 text-xs font-bold border border-white/10 pointer-events-auto"
          >
            <span className="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            <span>{toastMessage}</span>
          </motion.div>
        )}
      </AnimatePresence>

      {/* FLOATING ACTION BUBBLE (FAB) */}
      <div className="fixed bottom-6 right-6 z-50 flex flex-col items-end gap-3 pointer-events-none">
        
        {/* Quick Help Tip / Bubble Popover Hint (when closed) */}
        {!isOpen && (
          <motion.div
            initial={{ opacity: 0, scale: 0.8, y: 10 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            transition={{ delay: 1.5, duration: 0.5 }}
            className="bg-[#0f172a] text-white px-4 py-2.5 rounded-2xl shadow-xl flex items-center gap-2.5 max-w-xs border border-white/10 pointer-events-auto cursor-pointer select-none"
            onClick={handleOpenCompanion}
          >
            <div className="relative">
              <span className="flex h-2.5 w-2.5">
                <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                <span className="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
              </span>
            </div>
            <div className="text-[11px] font-bold tracking-wide">
              <div className="text-emerald-400">7X24H AI 陪跑在线</div>
              <div className="text-slate-300 font-medium">点击开启实操解答 & 每日情报 🚀</div>
            </div>
          </motion.div>
        )}

        {/* Core Floating Button */}
        {!isOpen && (
          <motion.button
            whileHover={{ scale: 1.08 }}
            whileTap={{ scale: 0.94 }}
            onClick={handleOpenCompanion}
            className="w-14 h-14 rounded-full bg-gradient-to-tr from-[#0050cb] via-blue-600 to-indigo-600 text-white flex items-center justify-center shadow-lg hover:shadow-xl hover:shadow-[#0050cb]/20 transition-all pointer-events-auto relative cursor-pointer border border-white/20"
            style={{ filter: 'drop-shadow(0 10px 15px rgba(0, 80, 203, 0.35))' }}
            id="ai-companion-fab"
          >
            {/* Glowing outer ring */}
            <span className="absolute -inset-1 rounded-full bg-blue-400/20 animate-pulse -z-10"></span>
            
            <Sparkles size={24} className="animate-pulse" />
            
            {/* Unread Alert Badge */}
            {unreadCount > 0 && (
              <span className="absolute -top-1.5 -right-1.5 w-5 h-5 bg-rose-500 text-white text-[10px] font-bold rounded-full flex items-center justify-center border border-white">
                {unreadCount}
              </span>
            )}
          </motion.button>
        )}
      </div>

      {/* EXPANDED PANEL CONTAINER */}
      <AnimatePresence>
        {isOpen && (
          <motion.div
            initial={{ opacity: 0, scale: 0.92, y: 50 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.92, y: 50 }}
            transition={{ type: 'spring', damping: 25, stiffness: 220 }}
            className="fixed bottom-6 right-6 z-50 w-full max-w-[420px] bg-white rounded-[28px] border border-slate-200/90 shadow-2xl overflow-hidden flex flex-col max-h-[640px] h-[85vh] font-sans selection:bg-[#0050cb]/15"
            style={{ filter: 'drop-shadow(0 20px 25px rgba(15, 23, 42, 0.15))' }}
            id="ai-companion-panel"
          >
            {/* Upper Top Headboard */}
            <div className="bg-gradient-to-r from-[#0050cb] to-indigo-700 text-white p-5 flex flex-col gap-2.5 shrink-0 relative overflow-hidden">
              {/* Decorative light grid */}
              <div className="absolute top-0 right-0 w-32 h-32 bg-white/10 rounded-full blur-3xl pointer-events-none"></div>
              
              <div className="flex justify-between items-center z-10">
                <div className="flex items-center gap-2">
                  <div className="w-8 h-8 rounded-xl bg-white/10 backdrop-blur-md flex items-center justify-center border border-white/20">
                    <Sparkles size={16} className="text-amber-300 fill-amber-300" />
                  </div>
                  <div>
                    <h3 className="text-sm font-extrabold tracking-wide flex items-center gap-1.5">
                      <span>GrowthPulse AI 陪跑教练</span>
                    </h3>
                    <div className="flex items-center gap-1.5 mt-0.5">
                      <span className="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                      <span className="text-[10px] text-blue-100 font-semibold">7X24H 随时解答实操疑问</span>
                    </div>
                  </div>
                </div>

                <div className="flex items-center gap-1.5">
                  {/* Minimize Button */}
                  <button 
                    onClick={() => setIsOpen(false)}
                    className="p-1.5 hover:bg-white/15 text-white/80 hover:text-white rounded-lg transition-colors cursor-pointer"
                    title="最小化窗口"
                  >
                    <X size={16} />
                  </button>
                </div>
              </div>

              {/* Navigation Tabs (3 distinct services requested) */}
              <div className="grid grid-cols-3 bg-black/15 p-1 rounded-xl border border-white/10 mt-1 z-10 shrink-0">
                <button
                  onClick={() => setActiveTab('push')}
                  className={`py-1.5 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1.5 cursor-pointer ${
                    activeTab === 'push' 
                      ? 'bg-white text-[#0050cb] shadow-xs' 
                      : 'text-blue-100 hover:text-white hover:bg-white/10'
                  }`}
                >
                  <Bell size={13} />
                  <span>每日推送</span>
                </button>
                
                <button
                  onClick={() => setActiveTab('chat')}
                  className={`py-1.5 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1.5 cursor-pointer ${
                    activeTab === 'chat' 
                      ? 'bg-white text-[#0050cb] shadow-xs' 
                      : 'text-blue-100 hover:text-white hover:bg-white/10'
                  }`}
                >
                  <MessageSquare size={13} />
                  <span>AI 沟通</span>
                </button>

                <button
                  onClick={() => setActiveTab('progress')}
                  className={`py-1.5 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1.5 cursor-pointer ${
                    activeTab === 'progress' 
                      ? 'bg-white text-[#0050cb] shadow-xs' 
                      : 'text-blue-100 hover:text-white hover:bg-white/10'
                  }`}
                >
                  <Activity size={13} />
                  <span>我的成长</span>
                </button>
              </div>
            </div>

            {/* TAB CONTENT PANEL - SCROLLABLE */}
            <div className="flex-grow overflow-y-auto bg-slate-50 p-4 space-y-4 scrollbar-thin">
              
              {/* TAB 1: DAILY PUSH INTEL & EXECUTION (每日推送、竞品、任务) */}
              {activeTab === 'push' && (
                <div className="space-y-4 animate-fadeIn">
                  
                  {/* Celebration Modal inside Task */}
                  <AnimatePresence>
                    {showCelebration && (
                      <motion.div 
                        initial={{ opacity: 0, scale: 0.95 }}
                        animate={{ opacity: 1, scale: 1 }}
                        exit={{ opacity: 0, scale: 0.95 }}
                        className="bg-emerald-600 text-white p-4 rounded-2xl space-y-2.5 shadow-xl relative border border-emerald-500 overflow-hidden"
                      >
                        <div className="absolute -top-10 -right-10 w-24 h-24 bg-white/10 rounded-full blur-2xl pointer-events-none"></div>
                        <div className="flex items-center gap-2">
                          <Award size={18} className="text-amber-300 animate-bounce fill-amber-300" />
                          <h4 className="text-xs font-extrabold">今日实操任务圆满完成！</h4>
                        </div>
                        <p className="text-[10px] text-emerald-100 leading-relaxed">
                          恭喜你！所有落地步骤均已成功执行并标记。当前账号<strong>「曝光加成指数」</strong>被 AI 评测提升 15%！
                        </p>
                        <div className="flex justify-between items-center text-[9px] text-emerald-200 border-t border-white/10 pt-1.5 font-bold">
                          <span>完成状态: A+ 级操盘</span>
                          <span>经验奖励: +100 EXP 🚀</span>
                        </div>
                      </motion.div>
                    )}
                  </AnimatePresence>

                  {/* Daily Active Progress Meter */}
                  <div className="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
                    <div className="flex justify-between items-center">
                      <span className="text-[10px] font-bold text-[#0050cb] tracking-wider uppercase">Today's Goal</span>
                      <span className="text-xs font-bold text-slate-700">今日陪跑进度: {completedPoints}%</span>
                    </div>
                    {/* Visual Progress Bar */}
                    <div className="w-full bg-slate-100 h-2.5 rounded-full overflow-hidden">
                      <div 
                        className="bg-gradient-to-r from-[#0050cb] to-indigo-600 h-full rounded-full transition-all duration-500" 
                        style={{ width: `${completedPoints}%` }}
                      ></div>
                    </div>
                    
                    <div className="flex items-center gap-2 bg-blue-50/50 border border-blue-100 p-2.5 rounded-xl">
                      <Info size={13} className="text-[#0050cb] shrink-0" />
                      <p className="text-[10px] text-slate-600 leading-relaxed">
                        一源多用体系，重在<strong>每日微小动作的落地落实</strong>。跟随 AI 节奏，保质保量打爆流量吧！
                      </p>
                    </div>
                  </div>

                  {/* Interactive Action Checklist (每日需落地执行的任务) */}
                  <div className="space-y-2">
                    <h4 className="text-xs font-bold text-slate-700 px-1 flex items-center gap-1.5">
                      <CheckSquare size={13} className="text-[#0050cb]" />
                      <span>🎯 每日需落地执行的任务</span>
                    </h4>
                    
                    <div className="space-y-2">
                      {tasks.map((t) => (
                        <div 
                          key={t.id}
                          onClick={() => handleToggleTask(t.id)}
                          className={`p-3 rounded-2xl border transition-all cursor-pointer flex items-start gap-3 bg-white ${
                            t.completed 
                              ? 'border-emerald-200 hover:border-emerald-300' 
                              : 'border-slate-200 hover:border-slate-300'
                          }`}
                        >
                          <button 
                            type="button" 
                            className="shrink-0 mt-0.5 cursor-pointer"
                          >
                            {t.completed ? (
                              <CheckCircle size={16} className="text-emerald-600 fill-emerald-50" />
                            ) : (
                              <div className="w-4 h-4 border-2 border-slate-300 hover:border-[#0050cb] rounded" />
                            )}
                          </button>
                          
                          <div className="space-y-1 flex-grow">
                            <span className={`text-[11px] font-bold block leading-relaxed ${
                              t.completed ? 'text-slate-400 line-through' : 'text-slate-700'
                            }`}>
                              {t.text}
                            </span>
                            <div className="flex items-center gap-2">
                              <span className={`text-[9px] font-bold px-1.5 py-0.2 rounded-md ${
                                t.completed 
                                  ? 'bg-emerald-50 text-emerald-700 border border-emerald-100' 
                                  : 'bg-indigo-50 text-indigo-700 border border-indigo-100'
                              }`}>
                                达成 +{t.points}%
                              </span>
                            </div>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>

                  {/* Competitor Intel Push (竞品情报监控) */}
                  <div className="space-y-2">
                    <h4 className="text-xs font-bold text-slate-700 px-1 flex items-center gap-1.5">
                      <Flame size={13} className="text-orange-500 fill-orange-500" />
                      <span>🔥 竞品情报最新动态监测 (今日)</span>
                    </h4>

                    <div className="space-y-2.5">
                      {competitorInsights.map((c) => (
                        <div key={c.id} className="bg-white p-3.5 rounded-2xl border border-slate-200 shadow-xs space-y-2">
                          <div className="flex justify-between items-center text-[10px]">
                            <span className="font-extrabold text-slate-800 flex items-center gap-1">
                              <User size={11} className="text-[#0050cb]" />
                              {c.account}
                            </span>
                            <span className="text-rose-600 font-extrabold bg-rose-50 px-1.5 py-0.5 rounded-md border border-rose-100 animate-pulse">
                              最新动作
                            </span>
                          </div>
                          
                          <p className="text-[11px] font-bold text-slate-700 leading-normal">
                            {c.action}
                          </p>

                          <div className="text-[9px] text-slate-500 bg-slate-50 p-2 rounded-xl border border-slate-100 leading-relaxed font-medium">
                            <strong className="text-slate-700 font-bold">数据热度：</strong> {c.metrics}
                            <div className="h-px bg-slate-200/60 my-1.5"></div>
                            <strong className="text-[#0050cb] font-bold">落地锦囊：</strong> {c.tip}
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>

                  {/* Industry trends list (行业动态风向标) */}
                  <div className="space-y-2">
                    <h4 className="text-xs font-bold text-slate-700 px-1 flex items-center gap-1.5">
                      <TrendingUp size={13} className="text-[#0050cb]" />
                      <span>📈 行业动态与流量风向标</span>
                    </h4>

                    <div className="grid grid-cols-1 gap-2.5">
                      {industryTrends.map((trend) => (
                        <div key={trend.id} className="bg-white p-3.5 rounded-2xl border border-slate-200 shadow-xs space-y-2">
                          <div className="flex justify-between items-center">
                            <span className="text-[10px] font-extrabold text-[#0050cb] bg-blue-50 px-2 py-0.5 rounded-md border border-blue-100">
                              {trend.platform}
                            </span>
                            <span className="text-xs font-extrabold text-emerald-600">
                              {trend.metric}
                            </span>
                          </div>
                          
                          <h5 className="text-[11px] font-extrabold text-slate-800 leading-normal">
                            {trend.topic}
                          </h5>

                          <p className="text-[10px] text-slate-500 leading-relaxed font-medium">
                            <strong className="text-indigo-600 font-extrabold">策略推荐：</strong> {trend.suggestion}
                          </p>
                        </div>
                      ))}
                    </div>
                  </div>

                </div>
              )}

              {/* TAB 2: AI Q&A CHAT INTERFACE (AI 实时沟通) */}
              {activeTab === 'chat' && (
                <div className="flex flex-col h-[400px] bg-white rounded-2xl border border-slate-200 overflow-hidden animate-fadeIn">
                  
                  {/* Messages Feed Area */}
                  <div className="flex-grow p-3 space-y-3 overflow-y-auto bg-slate-50/50">
                    {messages.map((m) => (
                      <div 
                        key={m.id}
                        className={`flex flex-col max-w-[85%] ${
                          m.sender === 'user' ? 'ml-auto items-end' : 'mr-auto items-start'
                        }`}
                      >
                        <div className={`p-3 rounded-2xl text-xs leading-relaxed font-medium ${
                          m.sender === 'user' 
                            ? 'bg-[#0050cb] text-white rounded-tr-xs shadow-xs font-semibold' 
                            : 'bg-white text-slate-700 border border-slate-200 shadow-xs rounded-tl-xs whitespace-pre-wrap'
                        }`}>
                          {m.text}
                        </div>
                        <span className="text-[8px] text-slate-400 mt-1 px-1 font-semibold">{m.time}</span>
                      </div>
                    ))}

                    {/* AI Typing Loader Indicator */}
                    {isTyping && (
                      <div className="flex flex-col mr-auto max-w-[85%] items-start animate-pulse">
                        <div className="bg-slate-100 border border-slate-200 p-2.5 rounded-2xl rounded-tl-xs text-[10px] text-slate-500 font-bold flex items-center gap-2">
                          <span className="flex h-1.5 w-1.5 relative">
                            <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-[#0050cb] opacity-75"></span>
                            <span className="relative inline-flex rounded-full h-1.5 w-1.5 bg-[#0050cb]"></span>
                          </span>
                          <span>7x24h 运营大脑正在思考并生成答案...</span>
                        </div>
                      </div>
                    )}
                    
                    <div ref={messagesEndRef} />
                  </div>

                  {/* Preset FAQs quick pills wrapper */}
                  <div className="p-2 border-t border-slate-100 bg-white space-y-1.5 shrink-0">
                    <span className="text-[9px] font-extrabold text-slate-400 px-1.5 flex items-center gap-1 uppercase">
                      <HelpCircle size={10} />
                      <span>点击快速提问 7x24H 运营实操技巧：</span>
                    </span>
                    <div className="flex flex-wrap gap-1.5 p-1 max-h-[85px] overflow-y-auto">
                      {PRESET_FAQS.map((faq) => (
                        <button
                          key={faq.short}
                          onClick={() => handleSendMessage(faq.q)}
                          disabled={isTyping}
                          className="px-2.5 py-1 bg-slate-50 hover:bg-[#0050cb]/5 text-[#0050cb] hover:text-[#0050cb] border border-slate-200 hover:border-[#0050cb]/30 rounded-lg text-[9px] font-extrabold transition-all text-left truncate max-w-[170px] cursor-pointer"
                        >
                          {faq.short}
                        </button>
                      ))}
                    </div>
                  </div>

                  {/* Chat Input form bar */}
                  <div className="p-2.5 border-t border-slate-150 bg-white flex items-center gap-2 shrink-0">
                    <input 
                      type="text"
                      value={chatInput}
                      onChange={(e) => setChatInput(e.target.value)}
                      onKeyDown={(e) => e.key === 'Enter' && handleSendMessage()}
                      placeholder="问我：怎么写好微信朋友圈文案？"
                      disabled={isTyping}
                      className="flex-grow bg-slate-100 focus:bg-white text-xs px-3 py-2.5 rounded-xl border border-slate-200 focus:border-[#0050cb] outline-none font-medium text-slate-700 transition-colors placeholder-slate-400"
                    />
                    <button
                      onClick={() => handleSendMessage()}
                      disabled={isTyping || !chatInput.trim()}
                      className="p-2.5 bg-[#0050cb] hover:bg-[#0040a3] disabled:bg-slate-200 text-white disabled:text-slate-400 rounded-xl transition-all cursor-pointer shrink-0"
                    >
                      <Send size={14} />
                    </button>
                  </div>

                </div>
              )}

              {/* TAB 3: COACHING TIMELINE & TRAJECTORY (我的成长) */}
              {activeTab === 'progress' && (
                <div className="space-y-4 animate-fadeIn">
                  
                  {/* Stats Block */}
                  <div className="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
                    <div className="flex items-center gap-2 border-b border-slate-100 pb-2">
                      <div className="w-8 h-8 rounded-full bg-indigo-50 flex items-center justify-center text-indigo-600 font-extrabold text-xs">
                        🏆
                      </div>
                      <div>
                        <div className="text-xs font-extrabold text-slate-800">{coachingStats.level}</div>
                        <div className="text-[10px] text-slate-400 font-semibold">当前经验等级 & 累计战勋</div>
                      </div>
                    </div>

                    {/* EXP bar */}
                    <div className="space-y-1">
                      <div className="flex justify-between text-[9px] font-bold text-slate-500">
                        <span>经验积分 (EXP)</span>
                        <span>{coachingStats.exp}</span>
                      </div>
                      <div className="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
                        <div className="bg-gradient-to-r from-indigo-500 to-indigo-700 h-full rounded-full" style={{ width: '69%' }}></div>
                      </div>
                    </div>

                    <div className="grid grid-cols-3 gap-2 pt-1">
                      <div className="bg-slate-50 p-2.5 rounded-xl text-center border border-slate-150">
                        <div className="text-xs font-black text-slate-800">{coachingStats.totalViews}</div>
                        <div className="text-[8px] text-slate-400 font-bold mt-0.5">累计总曝光</div>
                      </div>
                      <div className="bg-slate-50 p-2.5 rounded-xl text-center border border-slate-150">
                        <div className="text-xs font-black text-[#0050cb]">{coachingStats.ctrAverage}</div>
                        <div className="text-[8px] text-slate-400 font-bold mt-0.5">平均点击率</div>
                      </div>
                      <div className="bg-slate-50 p-2.5 rounded-xl text-center border border-slate-150">
                        <div className="text-xs font-black text-emerald-600">{coachingStats.leadsGenerated}</div>
                        <div className="text-[8px] text-slate-400 font-bold mt-0.5">私域沉淀</div>
                      </div>
                    </div>
                  </div>

                  {/* Operational Timeline Progress (陪跑轨迹) */}
                  <div className="space-y-2.5">
                    <h4 className="text-xs font-bold text-slate-700 px-1 flex items-center gap-1.5">
                      <Activity size={13} className="text-[#0050cb]" />
                      <span>📈 全链路陪跑轨迹记录</span>
                    </h4>

                    <div className="relative border-l-2 border-indigo-100 ml-3.5 pl-4 space-y-4">
                      
                      {/* Node 1 */}
                      <div className="relative">
                        <span className="absolute -left-[23px] top-1 w-3 h-3 rounded-full bg-[#0050cb] border-2 border-white ring-4 ring-blue-100"></span>
                        <div className="space-y-0.5">
                          <span className="text-[10px] text-slate-400 font-bold">第一阶段: 爆款定位 (已完成)</span>
                          <p className="text-[11px] font-bold text-slate-700">完成诊断，成功对齐「微免烫桑蚕丝企划」</p>
                        </div>
                      </div>

                      {/* Node 2 */}
                      <div className="relative">
                        <span className="absolute -left-[23px] top-1 w-3 h-3 rounded-full bg-indigo-500 border-2 border-white ring-4 ring-indigo-100"></span>
                        <div className="space-y-0.5">
                          <span className="text-[10px] text-[#0050cb] font-bold">第二阶段: 一源多发换能 (进行中)</span>
                          <p className="text-[11px] font-bold text-slate-700">正在生成各平台脚本，准备进行矩阵化分发</p>
                        </div>
                      </div>

                      {/* Node 3 */}
                      <div className="relative">
                        <span className="absolute -left-[22px] top-1 w-2 h-2 rounded-full bg-slate-300 border-2 border-white"></span>
                        <div className="space-y-0.5">
                          <span className="text-[10px] text-slate-400 font-bold">第三阶段: 私域裂变爆发 (即将解锁)</span>
                          <p className="text-[11px] font-medium text-slate-500">公域向自营微信私域自动化流量承接闭环</p>
                        </div>
                      </div>

                    </div>
                  </div>

                  {/* Real-time event log */}
                  <div className="bg-slate-100/70 p-3 rounded-2xl border border-slate-200/60 space-y-2">
                    <span className="text-[9px] font-extrabold text-slate-400 block uppercase">SYSTEM RUNTIME LOGS</span>
                    <div className="space-y-1.5">
                      {coachingLogs.map((log, idx) => (
                        <div key={idx} className="flex gap-2 text-[10px] text-slate-600 font-medium">
                          <span className="text-slate-400 shrink-0 font-bold">[{log.time}]</span>
                          <span className="leading-relaxed">{log.log}</span>
                        </div>
                      ))}
                    </div>
                  </div>

                  {/* Companion Settings & Preferences Toggle */}
                  <div className="p-3 bg-white border border-slate-200 rounded-2xl space-y-2.5">
                    <div className="text-[10px] font-extrabold text-slate-700 uppercase flex items-center gap-1">
                      <Settings size={12} className="text-[#0050cb]" />
                      <span>陪跑个性化设置</span>
                    </div>
                    <div className="flex justify-between items-center text-[11px] text-slate-600">
                      <span>每日推送频率</span>
                      <select className="bg-slate-50 border border-slate-200 text-[10px] font-bold rounded-lg px-2 py-1 outline-none text-slate-700">
                        <option>实时触发 (推荐)</option>
                        <option>每日清晨 8 点汇总</option>
                        <option>极简勿扰模式</option>
                      </select>
                    </div>
                  </div>

                </div>
              )}

            </div>

            {/* LOWER BOTTOM PERSISTENT FOOTER */}
            <div className="bg-slate-50 border-t border-slate-200 px-5 py-3.5 flex justify-between items-center shrink-0">
              <span className="text-[9px] text-slate-400 font-bold tracking-wider">GROWTHPULSE MATRIX SUITE</span>
              <button 
                onClick={() => {
                  setIsOpen(false);
                  showToast('AI 教练已缩回。需要我时，随时点击右下角气泡噢！');
                }}
                className="text-[10px] text-[#0050cb] hover:underline font-bold flex items-center gap-0.5 cursor-pointer"
              >
                <span>收起悬浮窗</span>
                <ChevronRight size={12} />
              </button>
            </div>

          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}
```

