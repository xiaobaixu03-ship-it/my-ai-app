# Dashboard\.tsx

```TypeScript
import { useState, FormEvent } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  Home,
  Search, 
  Bell, 
  Pin, 
  CheckCircle2, 
  Circle, 
  Plus, 
  TrendingUp, 
  Zap, 
  Clock, 
  AlertCircle,
  FileText,
  ChevronRight,
  Download,
  Settings,
  Flame,
  MousePointerClick,
  Check
} from 'lucide-react';
import { PageId, Task } from '../types';

interface DashboardProps {
  onNavigate: (page: PageId) => void;
  onGoBack: () => void;
  onGoHome: () => void;
}

export default function Dashboard({ onNavigate, onGoBack, onGoHome }: DashboardProps) {
  // Intel modal state
  const [activeIntel, setActiveIntel] = useState<'xhs' | 'dy' | 'keyword' | null>(null);

  // Task State
  const [tasks, setTasks] = useState<Task[]>([
    { id: '1', text: '回顾竞品热点内容', completed: true },
    { id: '2', text: '生成今日创意文案 3 篇', completed: true },
    { id: '3', text: '发布今日内容到小红书', completed: false },
  ]);
  const [newTaskText, setNewTaskText] = useState('');

  const toggleTask = (id: string) => {
    setTasks(tasks.map(t => t.id === id ? { ...t, completed: !t.completed } : t));
  };

  const addTask = (e: FormEvent) => {
    e.preventDefault();
    if (!newTaskText.trim()) return;
    setTasks([...tasks, {
      id: Date.now().toString(),
      text: newTaskText.trim(),
      completed: false
    }]);
    setNewTaskText('');
  };

  const completedCount = tasks.filter(t => t.completed).length;
  const taskProgress = tasks.length ? Math.round((completedCount / tasks.length) * 100) : 0;

  return (
    <div id="dashboard-root" className="bg-[#f3f5fa] min-h-screen text-[#191b24] font-sans pb-24 relative selection:bg-[#0050cb]/20">
      {/* Top Header */}
      <header className="bg-white border-b border-[#c2c6d8]/30 sticky top-0 z-40">
        <div className="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
          <div className="flex items-center gap-4">
            <button 
              onClick={onGoBack}
              className="p-2 hover:bg-[#ecedfa] text-[#424656] hover:text-[#0050cb] rounded-full transition-all flex items-center gap-1.5 text-sm font-semibold"
              title="返回上一页"
            >
              <ArrowLeft size={18} />
              <span>返回</span>
            </button>
            <button 
              onClick={onGoHome}
              className="p-2 hover:bg-[#ecedfa] text-[#424656] hover:text-[#0050cb] rounded-full transition-all flex items-center gap-1.5 text-sm font-semibold"
              title="回到首页"
            >
              <Home size={18} />
              <span>首页</span>
            </button>
            <div className="h-4 w-px bg-neutral-200"></div>
            <span className="font-bold text-lg text-[#0050cb]">GrowthPulse 工作台</span>
          </div>

          <div className="flex items-center gap-6">
            <div className="relative hidden md:block w-72">
              <span className="absolute inset-y-0 left-3 flex items-center text-neutral-400">
                <Search size={16} />
              </span>
              <input 
                type="text" 
                placeholder="搜索任务、策略或知识库..." 
                className="w-full bg-neutral-100 hover:bg-neutral-150 focus:bg-white text-xs py-2 pl-9 pr-4 rounded-xl border border-transparent focus:border-[#0050cb]/50 outline-none transition-all"
              />
            </div>
            
            <nav className="flex items-center gap-2">
              <button 
                className="px-4 py-2 bg-[#ecedfa] text-[#0050cb] font-semibold text-sm rounded-xl"
              >
                工作台
              </button>
              <button 
                onClick={() => onNavigate('brain')} 
                className="px-4 py-2 text-[#424656] hover:text-[#0050cb] font-medium text-sm rounded-xl hover:bg-neutral-50 transition-colors"
              >
                我的智库
              </button>
            </nav>

            <div className="flex items-center gap-3">
              <button className="p-2 hover:bg-neutral-100 rounded-xl relative text-[#424656]">
                <Bell size={20} />
                <span className="absolute top-1.5 right-1.5 w-2 h-2 bg-red-500 rounded-full"></span>
              </button>
              <div className="w-8 h-8 rounded-full overflow-hidden border border-[#0050cb]/30 shadow-inner">
                <img 
                  alt="User Avatar" 
                  className="w-full h-full object-cover" 
                  src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=100&q=80"
                  referrerPolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </header>

      {/* Main Body */}
      <main className="max-w-7xl mx-auto px-6 py-8">
        {/* Welcome Area */}
        <div className="bg-gradient-to-r from-white to-[#ecedfa]/40 p-6 md:p-8 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col md:flex-row justify-between items-start md:items-center gap-6 mb-8">
          <div className="space-y-2">
            <div className="flex flex-wrap items-center gap-3">
              <h1 className="text-2xl font-extrabold text-[#191b24]">早安，张敏。</h1>
              <span className="inline-flex items-center gap-1.5 px-3 py-1 bg-[#ecedfa] text-[#0050cb] text-xs font-bold rounded-lg border border-[#0050cb]/10">
                <Pin size={12} className="rotate-45" />
                当前方案：外贸 SOHO 小红书冷启动
              </span>
            </div>
            <p className="text-[#424656] text-sm flex items-center gap-2">
              <Flame size={16} className="text-amber-500 fill-amber-500" />
              你的 AI 总监今日已待命。目前市场热度正处于高位。
            </p>
          </div>
          
          <div className="w-full md:w-64 space-y-2">
            <div className="flex justify-between text-xs font-semibold">
              <span className="text-[#424656]">本周目标达成率</span>
              <span className="text-[#0050cb]">71%</span>
            </div>
            <div className="h-2 w-full bg-neutral-200 rounded-full overflow-hidden">
              <div className="h-full bg-gradient-to-r from-[#0050cb] to-blue-500 rounded-full" style={{ width: '71%' }}></div>
            </div>
          </div>
        </div>

        {/* Bento Grid */}
        <div className="grid grid-cols-1 lg:grid-cols-3 gap-8 mb-8">
          {/* Card 1: 今日任务 */}
          <div className="bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col">
            <div className="flex justify-between items-center mb-6">
              <div className="space-y-0.5">
                <h3 className="text-lg font-bold">今日任务</h3>
                <p className="text-xs text-[#424656]">今日计划执行步骤</p>
              </div>
              <div className="flex items-center gap-2">
                <span className="text-xs font-bold text-[#0050cb] bg-[#ecedfa] px-2 py-1 rounded-md">
                  {taskProgress}% 完成
                </span>
              </div>
            </div>

            {/* Task list */}
            <div className="space-y-3 flex-grow max-h-60 overflow-y-auto pr-1">
              {tasks.map(task => (
                <div 
                  key={task.id} 
                  onClick={() => toggleTask(task.id)}
                  className={`flex items-center justify-between p-3.5 rounded-2xl border transition-all cursor-pointer ${
                    task.completed 
                      ? 'bg-neutral-50/60 border-neutral-100 text-neutral-400 line-through' 
                      : 'bg-white border-neutral-200 text-[#191b24] hover:border-[#0050cb]/30 shadow-xs'
                  }`}
                >
                  <div className="flex items-center gap-3">
                    {task.completed ? (
                      <CheckCircle2 size={18} className="text-[#0050cb]" />
                    ) : (
                      <Circle size={18} className="text-neutral-400" />
                    )}
                    <span className="text-xs font-medium">{task.text}</span>
                  </div>
                </div>
              ))}
            </div>

            {/* Form */}
            <form onSubmit={addTask} className="mt-5 flex gap-2">
              <input 
                type="text"
                value={newTaskText}
                onChange={(e) => setNewTaskText(e.target.value)}
                placeholder="添加临时任务..."
                className="flex-grow bg-neutral-50 focus:bg-white text-xs px-3.5 py-3 rounded-xl border border-neutral-200 focus:border-[#0050cb]/40 outline-none transition-colors"
              />
              <button 
                type="submit"
                className="p-3 bg-[#0050cb] text-white rounded-xl hover:bg-[#003fa4] transition-colors shadow-sm"
              >
                <Plus size={16} />
              </button>
            </form>
          </div>

          {/* Card 2: 增长进度 */}
          <div className="bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col">
            <div className="flex justify-between items-center mb-6">
              <div className="space-y-0.5">
                <h3 className="text-lg font-bold">增长进度</h3>
                <p className="text-xs text-[#424656]">增长全闭环模块解锁率</p>
              </div>
              <span className="text-xs font-bold text-emerald-600 bg-emerald-50 px-2 py-1 rounded-md">65% 稳定中</span>
            </div>

            <div className="flex items-center gap-6 flex-grow py-2">
              <div className="relative shrink-0">
                {/* SVG circular indicator */}
                <svg className="w-28 h-28 transform -rotate-90">
                  <circle cx="56" cy="56" r="46" stroke="#f1f3f9" strokeWidth="8" fill="transparent" />
                  <circle cx="56" cy="56" r="46" stroke="#0050cb" strokeWidth="8" fill="transparent" 
                          strokeDasharray={2 * Math.PI * 46} strokeDashoffset={2 * Math.PI * 46 * (1 - 0.65)} />
                </svg>
                <div className="absolute inset-0 flex flex-col justify-center items-center">
                  <span className="text-xl font-extrabold text-[#191b24]">65%</span>
                  <span className="text-[10px] text-[#424656]">已解锁</span>
                </div>
              </div>

              <div className="space-y-2 flex-grow">
                <div className="flex items-center justify-between text-xs">
                  <span className="text-[#424656] flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-emerald-500"></span>
                    智能诊断
                  </span>
                  <span className="text-emerald-600 font-bold">已解锁</span>
                </div>
                <div className="flex items-center justify-between text-xs">
                  <span className="text-[#424656] flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-emerald-500"></span>
                    内容创意生成
                  </span>
                  <span className="text-emerald-600 font-bold">已解锁</span>
                </div>
                <div className="flex items-center justify-between text-xs">
                  <span className="text-[#424656] flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-emerald-500"></span>
                    竞品情报
                  </span>
                  <span className="text-emerald-600 font-bold">已解锁</span>
                </div>
                <div className="flex items-center justify-between text-xs">
                  <span className="text-[#424656] flex items-center gap-1">
                    <span className="w-2 h-2 rounded-full bg-neutral-300"></span>
                    渠道转化与归因
                  </span>
                  <span className="text-neutral-400 font-bold">未解锁</span>
                </div>
              </div>
            </div>
          </div>

          {/* Card 3: 情报速览 */}
          <div className="bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col">
            <div className="flex justify-between items-center mb-5">
              <div className="space-y-0.5">
                <h3 className="text-lg font-bold">情报速览</h3>
                <p className="text-xs text-[#424656]">实时抓取的最新行业情报</p>
              </div>
              <span className="w-2.5 h-2.5 bg-red-500 rounded-full animate-pulse"></span>
            </div>

            <div className="space-y-3.5 flex-grow">
              <div 
                onClick={() => setActiveIntel('xhs')}
                className="p-3 bg-neutral-50 hover:bg-[#0050cb]/5 border border-transparent hover:border-[#0050cb]/10 rounded-2xl transition-all flex justify-between items-center group cursor-pointer"
              >
                <div className="space-y-1">
                  <div className="flex items-center gap-1.5">
                    <span className="px-1.5 py-0.5 bg-red-100 text-red-600 text-[10px] font-bold rounded-sm">HOT</span>
                    <span className="text-xs font-bold text-[#191b24] group-hover:text-[#0050cb] transition-colors">小红书 2026 Q2 内容趋势</span>
                  </div>
                  <p className="text-[11px] text-[#424656]">早春通勤、原单外贸流量环比上涨 32%</p>
                </div>
                <ChevronRight size={14} className="text-neutral-400 group-hover:translate-x-1 transition-transform" />
              </div>

              <div 
                onClick={() => setActiveIntel('dy')}
                className="p-3 bg-neutral-50 hover:bg-[#0050cb]/5 border border-transparent hover:border-[#0050cb]/10 rounded-2xl transition-all flex justify-between items-center group cursor-pointer"
              >
                <div className="space-y-1">
                  <div className="flex items-center gap-1.5">
                    <span className="px-1.5 py-0.5 bg-blue-100 text-[#0050cb] text-[10px] font-bold rounded-sm">MONITOR</span>
                    <span className="text-xs font-bold text-[#191b24] group-hover:text-[#0050cb] transition-colors">竞品“大山贸易”投放波动</span>
                  </div>
                  <p className="text-[11px] text-[#424656]">该账号昨晚新增 2 篇轻法式穿搭热门笔记</p>
                </div>
                <ChevronRight size={14} className="text-neutral-400 group-hover:translate-x-1 transition-transform" />
              </div>

              <div 
                onClick={() => setActiveIntel('keyword')}
                className="p-3 bg-neutral-50 hover:bg-[#0050cb]/5 border border-transparent hover:border-[#0050cb]/10 rounded-2xl transition-all flex justify-between items-center group cursor-pointer"
              >
                <div className="space-y-1">
                  <div className="flex items-center gap-1.5">
                    <span className="px-1.5 py-0.5 bg-amber-100 text-amber-700 text-[10px] font-bold rounded-sm">KEYWORD</span>
                    <span className="text-xs font-bold text-[#191b24] group-hover:text-[#0050cb] transition-colors">行业高频词：极简通勤</span>
                  </div>
                  <p className="text-[11px] text-[#424656]">早春搜索指数攀升，建议文案标签合并</p>
                </div>
                <ChevronRight size={14} className="text-neutral-400 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>
        </div>

        {/* Secondary Content Row */}
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
          {/* Left Chart/Visual Analytics (8 cols) */}
          <div className="lg:col-span-8 bg-white p-8 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col justify-between relative overflow-hidden">
            <div className="z-10 max-w-lg space-y-4">
              <span className="text-xs font-bold text-[#0050cb] uppercase tracking-wider">AI Insight Report</span>
              <h3 className="text-xl md:text-2xl font-extrabold text-[#191b24]">本周流量转化模型分析</h3>
              <p className="text-[#424656] text-xs md:text-sm leading-relaxed">
                基于 AI 的多维度分析显示，您的内容在晚间 8:00 - 10:00 的互动率最高，建议调整发布频率。同时，针对“轻通勤”概念的转化率比传统“职业装”概念高出约 43%。
              </p>
              
              <div className="flex gap-3 pt-4">
                <button className="px-5 py-2 bg-[#0050cb] text-white font-bold text-xs rounded-xl hover:bg-[#003fa4] transition-all flex items-center gap-1.5 shadow-sm active:scale-95">
                  <Download size={14} />
                  下载报告
                </button>
                <button className="px-5 py-2 bg-neutral-100 hover:bg-neutral-200 text-[#424656] font-bold text-xs rounded-xl transition-all flex items-center gap-1.5 active:scale-95">
                  <Settings size={14} />
                  详细配置
                </button>
              </div>
            </div>

            {/* Graphical representation overlay (representing the abstract 3D visual on the right) */}
            <div className="absolute right-0 bottom-0 top-0 w-1/3 bg-gradient-to-l from-[#ecedfa]/30 to-transparent pointer-events-none hidden md:flex items-center justify-center p-6">
              <div className="relative w-full h-32 border-b border-l border-neutral-200 flex items-end gap-1.5">
                <div className="h-[20%] w-full bg-[#0050cb]/20 rounded-t-sm"></div>
                <div className="h-[45%] w-full bg-[#0050cb]/40 rounded-t-sm"></div>
                <div className="h-[35%] w-full bg-[#0050cb]/60 rounded-t-sm"></div>
                <div className="h-[75%] w-full bg-[#0050cb] rounded-t-sm relative">
                  <span className="absolute -top-6 left-1/2 -translate-x-1/2 text-[9px] font-bold text-[#0050cb]">MAX</span>
                </div>
                <div className="h-[55%] w-full bg-[#0050cb]/80 rounded-t-sm"></div>
                <div className="h-[90%] w-full bg-[#0050cb] rounded-t-sm animate-pulse"></div>
              </div>
            </div>
          </div>

          {/* Right AI Advice Card (4 cols) */}
          <div className="lg:col-span-4 bg-[#0050cb] text-white p-8 rounded-3xl shadow-lg flex flex-col justify-between relative overflow-hidden group">
            {/* Soft background light */}
            <div className="absolute right-0 bottom-0 w-32 h-32 bg-white/10 rounded-full blur-2xl group-hover:scale-110 transition-transform pointer-events-none"></div>

            <div className="space-y-4 relative z-10">
              <div className="flex items-center gap-2">
                <span className="p-1.5 bg-white/10 rounded-lg text-white">
                  <Zap size={16} />
                </span>
                <span className="text-xs font-bold uppercase tracking-wider text-white/80">AI 总监建议</span>
              </div>
              <p className="text-sm leading-relaxed font-medium">
                “检测到您的主要竞品正在尝试转型。建议您增加‘面料透气性’和‘耐用性’相关的文案比重，以在接下来的差异化竞争中占得先机。”
              </p>
            </div>

            <div className="pt-8 relative z-10 flex justify-between items-center border-t border-white/15">
              <div className="flex items-center gap-1.5">
                <span className="relative flex h-2 w-2">
                  <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                  <span className="relative inline-flex rounded-full h-2 w-2 bg-emerald-400"></span>
                </span>
                <span className="text-xs text-white/70">实时分析中...</span>
              </div>
              <button 
                onClick={() => onNavigate('chat')}
                className="text-xs font-bold text-white hover:text-neutral-200 transition-colors flex items-center gap-1"
              >
                立即对话
                <ChevronRight size={14} />
              </button>
            </div>
          </div>
        </div>
      </main>

      {/* Desktop Bottom Floating Navigation Overlay */}
      <div className="fixed bottom-6 left-1/2 -translate-x-1/2 bg-[#191b24] text-white px-6 py-4.5 rounded-full shadow-2xl z-40 border border-white/10 flex items-center gap-6 max-w-md w-[calc(100%-2rem)]">
        <span className="text-xs font-semibold text-neutral-400 uppercase tracking-widest pl-2 border-r border-neutral-700 pr-4">Quick</span>
        <div className="flex items-center justify-between flex-grow">
          <button className="text-xs font-semibold text-neutral-300 hover:text-white hover:scale-105 transition-all flex flex-col items-center gap-0.5">
            <span>新建目标</span>
          </button>
          <button 
            onClick={() => onNavigate('skill')}
            className="px-4 py-1.5 bg-[#0050cb] text-white rounded-full text-xs font-bold hover:bg-[#003fa4] transition-all scale-105 shadow-md flex items-center gap-1 active:scale-95"
          >
            <Zap size={12} className="fill-white" />
            快速创作
          </button>
          <button 
            onClick={() => setActiveIntel('dy')}
            className="text-xs font-semibold text-neutral-300 hover:text-white hover:scale-105 transition-all flex flex-col items-center gap-0.5"
          >
            <span>竞品雷达</span>
          </button>
          <button 
            onClick={() => onNavigate('replay')}
            className="text-xs font-semibold text-neutral-300 hover:text-white hover:scale-105 transition-all flex flex-col items-center gap-0.5"
          >
            <span>数据复盘</span>
          </button>
        </div>
      </div>

      {/* Intelligence Details Modal */}
      <AnimatePresence>
        {activeIntel !== null && (
          <div className="fixed inset-0 bg-black/60 backdrop-blur-xs z-50 flex items-center justify-center p-4">
            <motion.div 
              initial={{ opacity: 0, scale: 0.95, y: 20 }}
              animate={{ opacity: 1, scale: 1, y: 0 }}
              exit={{ opacity: 0, scale: 0.95, y: 20 }}
              className="bg-white rounded-3xl max-w-lg w-full overflow-hidden border border-[#c2c6d8]/30 shadow-2xl flex flex-col"
            >
              {/* Modal Header */}
              <div className="p-6 border-b border-neutral-100 flex justify-between items-center bg-neutral-50/50">
                <div className="flex items-center gap-2">
                  <span className="w-2.5 h-2.5 bg-[#0050cb] rounded-full animate-pulse"></span>
                  <h3 className="font-extrabold text-base text-[#191b24]">
                    {activeIntel === 'xhs' && '📈 小红书 Q2 早春爆款趋势报告'}
                    {activeIntel === 'dy' && '🕵️ 竞品“大山贸易”实时雷达监控'}
                    {activeIntel === 'keyword' && '🎯 消费者核心需求与痛点矿工'}
                  </h3>
                </div>
                <button 
                  onClick={() => setActiveIntel(null)}
                  className="w-8 h-8 rounded-full bg-neutral-100 hover:bg-neutral-200 text-neutral-500 font-bold flex items-center justify-center transition-colors text-xs"
                >
                  ✕
                </button>
              </div>

              {/* Modal Content */}
              <div className="p-6 space-y-5 flex-grow overflow-y-auto max-h-[420px] text-xs leading-relaxed">
                {activeIntel === 'xhs' && (
                  <div className="space-y-4">
                    <div className="bg-blue-50 border border-blue-100 p-4 rounded-2xl flex justify-between items-center">
                      <div>
                        <span className="text-[10px] text-blue-800 font-bold block uppercase tracking-wider">流量上涨指数</span>
                        <p className="text-xl font-extrabold text-[#0050cb]">+32.4% 环比增长</p>
                      </div>
                      <span className="text-2xl">🔥</span>
                    </div>

                    <div className="space-y-2">
                      <h4 className="font-bold text-neutral-700 text-xs">趋势词云提炼：</h4>
                      <div className="flex flex-wrap gap-1.5">
                        {['早春真丝', '老钱风通勤', '法式冷色调', '桑蚕丝日常', '小众原单', '高质感衬衫'].map(tag => (
                          <span key={tag} className="px-2.5 py-1 bg-neutral-100 text-neutral-600 rounded-lg font-medium">{tag}</span>
                        ))}
                      </div>
                    </div>

                    <div className="space-y-2 text-neutral-600">
                      <h4 className="font-bold text-[#191b24] text-xs">AI 增长行动策略建议：</h4>
                      <p>目前 <strong>“老钱风真丝通勤”</strong> 在高消费力女性群体中表现出极强的自然转化，搜索粘性极佳。我们的品牌大脑已将此类标签注入文案底座。</p>
                      <p className="p-3 bg-neutral-50 border-l-2 border-[#0050cb] rounded-r-xl">建议立即去 <strong>“增长执行舱”</strong>，使用 <strong>欧美风丝绸衬衫</strong> 风格词生成多平台分发稿，抢占先发流量。</p>
                    </div>
                  </div>
                )}

                {activeIntel === 'dy' && (
                  <div className="space-y-4">
                    <div className="bg-[#191b24] text-white p-4 rounded-2xl flex justify-between items-center border border-white/5">
                      <div>
                        <span className="text-[10px] text-neutral-400 font-bold block uppercase">竞品监测目标</span>
                        <p className="text-sm font-extrabold text-[#00e3ff]">大山贸易 (真丝自营工厂)</p>
                      </div>
                      <span className="text-xs bg-red-600 px-2 py-0.5 rounded-full font-bold">高频发布中</span>
                    </div>

                    <div className="space-y-2">
                      <h4 className="font-bold text-neutral-700 text-xs">近 24 小时大热文案拆解：</h4>
                      <p className="p-3 bg-neutral-50 border-l-2 border-red-500 rounded-r-xl font-mono text-[11px] text-neutral-700">
                        “为什么你穿几百的化纤见客户老觉得掉价？100%桑蚕丝才是在职场不费吹灰之力的底气...”
                      </p>
                    </div>

                    <div className="space-y-2 text-neutral-600">
                      <h4 className="font-bold text-[#191b24] text-xs">大山贸易核心转化打法：</h4>
                      <p>核心通过对 <strong>“低廉聚酯纤维面料”</strong> 的降维痛点打击，吸引一二线职场精英白领，迅速引流微信私域成交，转化率极高。</p>
                      <p className="font-bold text-[#0050cb]">🚀 GrowthPulse 应对策略：已自动为您构建了反击面料卖点。可一键生成您的品牌差异化话术！</p>
                    </div>
                  </div>
                )}

                {activeIntel === 'keyword' && (
                  <div className="space-y-4">
                    <div className="bg-amber-50 border border-amber-100 p-4 rounded-2xl flex justify-between items-center text-amber-900">
                      <div>
                        <span className="text-[10px] text-amber-800 font-bold block uppercase">评论区语意提炼报告</span>
                        <p className="text-sm font-extrabold text-amber-950">1,024条评论细致扫描</p>
                      </div>
                      <span className="text-2xl">🕵️</span>
                    </div>

                    <div className="space-y-2.5">
                      <h4 className="font-bold text-neutral-700 text-xs">提取的核心高频痛点：</h4>
                      <div className="space-y-2">
                        <div className="flex gap-2 items-start">
                          <span className="bg-red-100 text-red-700 text-[9px] px-1.5 py-0.5 rounded font-bold shrink-0">42% 痛点</span>
                          <p className="text-neutral-600 text-[11px]">“真丝衬衫虽然好看，但洗一次就起皱，根本没时间熨烫，太娇贵了！”</p>
                        </div>
                        <div className="flex gap-2 items-start">
                          <span className="bg-red-100 text-red-700 text-[9px] px-1.5 py-0.5 rounded font-bold shrink-0">28% 痛点</span>
                          <p className="text-neutral-600 text-[11px]">“有些通勤衬衫版型太死板，穿着像卖保险的，想要法式松弛慵懒感一些的。”</p>
                        </div>
                      </div>
                    </div>

                    <div className="space-y-2 text-neutral-600">
                      <h4 className="font-bold text-[#191b24] text-xs">AI 爆款应对标签（已自动同步后台）：</h4>
                      <div className="flex flex-wrap gap-1">
                        <span className="px-2 py-0.5 bg-emerald-50 text-emerald-800 border border-emerald-150 rounded text-[10px] font-bold">#抗皱微免烫工艺</span>
                        <span className="px-2 py-0.5 bg-emerald-50 text-emerald-800 border border-emerald-150 rounded text-[10px] font-bold">#轻法式慵懒剪裁</span>
                      </div>
                    </div>
                  </div>
                )}
              </div>

              {/* Modal Footer */}
              <div className="p-4 border-t border-neutral-100 flex gap-2 justify-end bg-neutral-50/50">
                <button 
                  onClick={() => setActiveIntel(null)}
                  className="px-4 py-2 bg-neutral-200 hover:bg-neutral-300 text-neutral-700 font-bold rounded-xl transition-colors"
                >
                  关闭
                </button>
                {activeIntel !== 'keyword' && (
                  <button 
                    onClick={() => {
                      setActiveIntel(null);
                      onNavigate('skill');
                    }}
                    className="px-5 py-2 bg-[#0050cb] hover:bg-[#003fa4] text-white font-bold rounded-xl shadow-sm transition-all"
                  >
                    立即去文案创作
                  </button>
                )}
              </div>
            </motion.div>
          </div>
        )}
      </AnimatePresence>
    </div>
  );
}
```

