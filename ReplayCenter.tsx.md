# ReplayCenter\.tsx

```TypeScript
import { useState } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  Home, 
  TrendingDown, 
  TrendingUp, 
  Calculator, 
  Layers, 
  Sparkles, 
  RefreshCw, 
  Trash2, 
  DollarSign, 
  PieChart as PieIcon, 
  ChevronRight, 
  AlertCircle,
  Percent,
  TrendingUp as TrendUpIcon,
  HelpCircle,
  Settings
} from 'lucide-react';
import { PageId } from '../types';

interface ReplayCenterProps {
  onGoBack: () => void;
  onGoHome: () => void;
}

export default function ReplayCenter({ onGoBack, onGoHome }: ReplayCenterProps) {
  // Tabs: 'attribution' (线索归因) | 'roi' (ROI计算器) | 'iteration' (策略微调)
  const [activeTab, setActiveTab] = useState<'attribution' | 'roi' | 'iteration'>('attribution');

  // Interactive ROI Calculator State
  const [targetCAC, setTargetCAC] = useState<number>(350); // CNY
  const [channelSpend, setChannelSpend] = useState({
    xhs: 4200,
    dy: 7800,
    wx: 3000,
    wechatFeed: 1500
  });
  const [channelLeads, setChannelLeads] = useState({
    xhs: 18,
    dy: 15,
    wx: 12,
    wechatFeed: 3
  });

  // Calculate stats
  const cacXhs = Math.round(channelSpend.xhs / (channelLeads.xhs || 1));
  const cacDy = Math.round(channelSpend.dy / (channelLeads.dy || 1));
  const cacWx = Math.round(channelSpend.wx / (channelLeads.wx || 1));
  const cacWechatFeed = Math.round(channelSpend.wechatFeed / (channelLeads.wechatFeed || 1));

  // Simulated Attribution Data
  const attributionLogs = [
    { id: 1, source: '小红书图文', content: '外贸SOHO怎样低成本找客户？（合规拦截案例）', leads: 8, cost: '¥210/人', conversion: '6.4%', status: 'high' },
    { id: 2, source: '抖音短视频', content: '跨境女装10天冷启动实录（节奏型口播脚本）', leads: 11, cost: '¥520/人', conversion: '2.1%', status: 'low' },
    { id: 3, source: '微信视频号', content: '手把手教你配置合规安全的私域引流链路', leads: 12, cost: '¥250/人', conversion: '8.2%', status: 'high' },
    { id: 4, source: '微信公众号', content: '行业揭秘：那些被平台封禁的危险引流操作', leads: 3, cost: '¥500/人', conversion: '1.4%', status: 'low' },
    { id: 5, source: '私域朋友圈', content: '异业流量裂变：两周突破300个高精准客户', leads: 4, cost: '¥375/人', conversion: '4.8%', status: 'medium' }
  ];

  const handleUpdateSpend = (channel: string, value: string) => {
    const num = parseFloat(value) || 0;
    setChannelSpend(prev => ({ ...prev, [channel]: num }));
  };

  const handleUpdateLeads = (channel: string, value: string) => {
    const num = parseInt(value, 10) || 0;
    setChannelLeads(prev => ({ ...prev, [channel]: num }));
  };

  return (
    <div className="min-h-screen bg-[#f7f8fc] text-[#1e2229] font-sans pb-12">
      {/* Header */}
      <header className="sticky top-0 z-40 bg-white border-b border-[#ecedfa] px-6 py-4 flex items-center justify-between shadow-sm">
        <div className="flex items-center gap-3">
          <button 
            onClick={onGoBack}
            className="p-2 hover:bg-[#ecedfa] text-[#424656] hover:text-[#0050cb] rounded-full transition-all flex items-center gap-1 text-sm font-semibold"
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
          <span className="font-bold text-lg text-[#0050cb] flex items-center gap-1.5">
            <Calculator size={20} className="text-[#0050cb]" />
            GrowthPulse Replay · 增长复盘仪
          </span>
        </div>
        
        <span className="text-xs bg-emerald-50 text-emerald-700 px-3 py-1 rounded-full border border-emerald-200 font-semibold">
          线索级智能归因 · 已就绪
        </span>
      </header>

      <main className="max-w-6xl mx-auto px-4 py-8 space-y-8">
        {/* Top Banner */}
        <div className="bg-gradient-to-r from-[#111827] to-[#1f2937] text-white rounded-3xl p-6 md:p-8 shadow-md relative overflow-hidden">
          <div className="absolute top-0 right-0 w-64 h-64 bg-indigo-500/10 rounded-full -mr-20 -mt-20 blur-xl"></div>
          <div className="relative z-10 space-y-2">
            <span className="text-xs bg-indigo-500/20 text-indigo-300 font-bold px-2.5 py-1 rounded-md border border-indigo-500/30">
              PRD 2.0 智能数据流
            </span>
            <h2 className="text-xl md:text-2xl font-bold">科学数据复盘，拒绝“盲目获客”</h2>
            <p className="text-sm text-neutral-400 max-w-2xl leading-relaxed">
              增长复盘仪帮助您解决 “钱花出去了，不知道哪个内容和平台带来了真实线索” 的归因难题。系统通过绑定内容数据与私域微信号，实现线索漏斗全链路闭环，辅助您动态调整营销精力。
            </p>
          </div>
        </div>

        {/* Tab switcher */}
        <div className="bg-white p-1.5 rounded-2xl border border-[#ecedfa] flex gap-2 max-w-md shadow-sm">
          <button
            onClick={() => setActiveTab('attribution')}
            className={`flex-1 py-3 text-center rounded-xl text-sm font-bold transition-all flex items-center justify-center gap-1.5 ${
              activeTab === 'attribution' 
                ? 'bg-[#0050cb] text-white' 
                : 'text-[#424656] hover:text-[#0050cb] hover:bg-[#f7f8fc]'
            }`}
          >
            <Layers size={16} />
            <span>线索归因看板</span>
          </button>
          
          <button
            onClick={() => setActiveTab('roi')}
            className={`flex-1 py-3 text-center rounded-xl text-sm font-bold transition-all flex items-center justify-center gap-1.5 ${
              activeTab === 'roi' 
                ? 'bg-[#0050cb] text-white' 
                : 'text-[#424656] hover:text-[#0050cb] hover:bg-[#f7f8fc]'
            }`}
          >
            <Calculator size={16} />
            <span>渠道ROI计算器</span>
          </button>

          <button
            onClick={() => setActiveTab('iteration')}
            className={`flex-1 py-3 text-center rounded-xl text-sm font-bold transition-all flex items-center justify-center gap-1.5 ${
              activeTab === 'iteration' 
                ? 'bg-[#0050cb] text-white' 
                : 'text-[#424656] hover:text-[#0050cb] hover:bg-[#f7f8fc]'
            }`}
          >
            <Sparkles size={16} />
            <span>每周策略迭代建议</span>
          </button>
        </div>

        {/* Content Area */}
        <AnimatePresence mode="wait">
          {activeTab === 'attribution' && (
            <motion.div
              key="attribution"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              className="space-y-6"
            >
              {/* Stats overview */}
              <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div className="bg-white p-5 rounded-2xl border border-[#ecedfa] shadow-sm">
                  <span className="text-xs text-neutral-400 font-semibold block">本月全网触达曝光</span>
                  <div className="flex items-baseline gap-2 mt-1">
                    <span className="text-2xl font-bold tracking-tight">142,850</span>
                    <span className="text-xs text-emerald-600 font-bold flex items-center gap-0.5">
                      <TrendingUp size={12} /> +12.3%
                    </span>
                  </div>
                </div>

                <div className="bg-white p-5 rounded-2xl border border-[#ecedfa] shadow-sm">
                  <span className="text-xs text-neutral-400 font-semibold block">新增高意向线索</span>
                  <div className="flex items-baseline gap-2 mt-1">
                    <span className="text-2xl font-bold tracking-tight">48 </span>
                    <span className="text-xs text-emerald-600 font-bold flex items-center gap-0.5">
                      <TrendingUp size={12} /> +18.5%
                    </span>
                  </div>
                </div>

                <div className="bg-white p-5 rounded-2xl border border-[#ecedfa] shadow-sm">
                  <span className="text-xs text-neutral-400 font-semibold block">全网平均线索转化率</span>
                  <div className="flex items-baseline gap-2 mt-1">
                    <span className="text-2xl font-bold tracking-tight">4.3%</span>
                    <span className="text-xs text-emerald-600 font-bold flex items-center gap-0.5">
                      <TrendingUp size={12} /> +0.8%
                    </span>
                  </div>
                </div>

                <div className="bg-white p-5 rounded-2xl border border-[#ecedfa] shadow-sm">
                  <span className="text-xs text-neutral-400 font-semibold block">全网综合获客成本 (CAC)</span>
                  <div className="flex items-baseline gap-2 mt-1">
                    <span className="text-2xl font-bold tracking-tight text-[#0050cb]">¥343.7</span>
                    <span className="text-xs text-[#0050cb] font-bold flex items-center gap-0.5">
                      <TrendingDown size={12} /> -6.4%
                    </span>
                  </div>
                </div>
              </div>

              {/* Attribution Logs List */}
              <div className="bg-white rounded-3xl border border-[#ecedfa] shadow-sm overflow-hidden">
                <div className="px-6 py-5 border-b border-[#ecedfa] flex flex-wrap items-center justify-between gap-4">
                  <div>
                    <h3 className="font-bold text-base text-[#1e2229]">线索关联与追踪列表</h3>
                    <p className="text-xs text-neutral-400 mt-1">系统已将曝光互动数据与私域/表单端提交的真实客户进行关联归因</p>
                  </div>
                  
                  <button className="text-xs text-[#0050cb] font-bold hover:underline flex items-center gap-1">
                    <span>同步社交媒体API数据</span>
                    <RefreshCw size={12} />
                  </button>
                </div>

                <div className="overflow-x-auto">
                  <table className="w-full text-left border-collapse">
                    <thead>
                      <tr className="bg-[#f7f8fc] border-b border-[#ecedfa] text-xs font-semibold text-[#424656]">
                        <th className="px-6 py-3">渠道来源</th>
                        <th className="px-6 py-3">关联核心内容</th>
                        <th className="px-6 py-3 text-center">产生高意向线索</th>
                        <th className="px-6 py-3">折算综合成本</th>
                        <th className="px-6 py-3">私域转化效率</th>
                        <th className="px-6 py-3 text-center">状态评定</th>
                      </tr>
                    </thead>
                    <tbody className="divide-y divide-[#ecedfa] text-xs md:text-sm">
                      {attributionLogs.map((log) => (
                        <tr key={log.id} className="hover:bg-[#fcfcff] transition-colors">
                          <td className="px-6 py-4 font-bold text-[#1e2229]">
                            <span className="bg-[#ecedfa] text-[#0050cb] px-2.5 py-1 rounded-md">
                              {log.source}
                            </span>
                          </td>
                          <td className="px-6 py-4 text-[#424656] max-w-xs truncate font-medium">{log.content}</td>
                          <td className="px-6 py-4 text-center font-bold text-[#1e2229]">{log.leads} 人</td>
                          <td className="px-6 py-4 text-neutral-500 font-semibold font-mono">{log.cost}</td>
                          <td className="px-6 py-4 font-bold text-emerald-600 font-mono">{log.conversion}</td>
                          <td className="px-6 py-4 text-center">
                            {log.status === 'high' && (
                              <span className="bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-full border border-emerald-100 font-bold text-xs">
                                爆款高效
                              </span>
                            )}
                            {log.status === 'medium' && (
                              <span className="bg-blue-50 text-blue-700 px-2.5 py-1 rounded-full border border-blue-100 font-bold text-xs">
                                表现稳健
                              </span>
                            )}
                            {log.status === 'low' && (
                              <span className="bg-rose-50 text-rose-700 px-2.5 py-1 rounded-full border border-rose-100 font-bold text-xs">
                                成本偏高
                              </span>
                            )}
                          </td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </motion.div>
          )}

          {activeTab === 'roi' && (
            <motion.div
              key="roi"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              className="grid grid-cols-1 md:grid-cols-3 gap-8"
            >
              {/* ROI Controls */}
              <div className="bg-white rounded-3xl p-6 border border-[#ecedfa] shadow-sm space-y-6">
                <div className="flex items-center gap-2 border-b border-[#ecedfa] pb-4">
                  <Calculator className="text-[#0050cb]" size={18} />
                  <h3 className="font-bold text-[#1e2229]">动态 ROI 计算参数</h3>
                </div>

                <div className="space-y-4">
                  <div>
                    <label className="text-xs font-bold text-[#424656] flex items-center justify-between">
                      <span>可忍受最高客单线索成本 (CAC 阈值)</span>
                      <span className="text-[#0050cb] font-mono font-bold">¥{targetCAC} / 人</span>
                    </label>
                    <input 
                      type="range" 
                      min="100" 
                      max="1000" 
                      step="25"
                      value={targetCAC} 
                      onChange={(e) => setTargetCAC(parseInt(e.target.value))}
                      className="w-full accent-[#0050cb] mt-2 cursor-pointer"
                    />
                    <span className="text-neutral-400 text-[10px] block mt-1">高于此阈值的获客渠道，AI 将自动标注为【建议缩减】或【停止投放】。</span>
                  </div>

                  <div className="h-px bg-neutral-100"></div>

                  <div className="space-y-3">
                    <span className="text-xs font-bold text-[#1e2229] block">编辑推广开支 (¥)</span>
                    
                    <div className="grid grid-cols-2 gap-3">
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">小红书开支</label>
                        <input 
                          type="number" 
                          value={channelSpend.xhs} 
                          onChange={(e) => handleUpdateSpend('xhs', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">小红书获取线索</label>
                        <input 
                          type="number" 
                          value={channelLeads.xhs} 
                          onChange={(e) => handleUpdateLeads('xhs', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                    </div>

                    <div className="grid grid-cols-2 gap-3">
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">抖音短视频开支</label>
                        <input 
                          type="number" 
                          value={channelSpend.dy} 
                          onChange={(e) => handleUpdateSpend('dy', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">抖音获取线索</label>
                        <input 
                          type="number" 
                          value={channelLeads.dy} 
                          onChange={(e) => handleUpdateLeads('dy', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                    </div>

                    <div className="grid grid-cols-2 gap-3">
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">微信私域引流开支</label>
                        <input 
                          type="number" 
                          value={channelSpend.wx} 
                          onChange={(e) => handleUpdateSpend('wx', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">微信引流获取线索</label>
                        <input 
                          type="number" 
                          value={channelLeads.wx} 
                          onChange={(e) => handleUpdateLeads('wx', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                    </div>

                    <div className="grid grid-cols-2 gap-3">
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">微信朋友圈广告</label>
                        <input 
                          type="number" 
                          value={channelSpend.wechatFeed} 
                          onChange={(e) => handleUpdateSpend('wechatFeed', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                      <div>
                        <label className="text-[10px] text-neutral-500 font-bold block mb-1">微信广告获取线索</label>
                        <input 
                          type="number" 
                          value={channelLeads.wechatFeed} 
                          onChange={(e) => handleUpdateLeads('wechatFeed', e.target.value)}
                          className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-[#0050cb] font-bold"
                        />
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              {/* ROI Results Display */}
              <div className="bg-white rounded-3xl p-6 border border-[#ecedfa] shadow-sm md:col-span-2 flex flex-col justify-between space-y-6">
                <div>
                  <div className="flex items-center gap-2 border-b border-[#ecedfa] pb-4 mb-4">
                    <PieIcon className="text-[#0050cb]" size={18} />
                    <h3 className="font-bold text-[#1e2229]">渠道单客获客成本评估 (CAC)</h3>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                    {/* Channel 1: XHS */}
                    <div className="bg-[#f7f8fc] p-4 rounded-2xl border border-[#ecedfa] flex flex-col justify-between">
                      <div>
                        <div className="flex justify-between items-center">
                          <span className="text-sm font-bold">小红书图文</span>
                          <span className={`text-xs px-2.5 py-0.5 rounded-full font-bold border ${
                            cacXhs <= targetCAC 
                              ? 'bg-emerald-50 text-emerald-700 border-emerald-100' 
                              : 'bg-rose-50 text-rose-700 border-rose-100'
                          }`}>
                            {cacXhs <= targetCAC ? '高度达标' : '高于阈值'}
                          </span>
                        </div>
                        <div className="mt-3">
                          <span className="text-xs text-neutral-400">折算单客成本 (CAC)</span>
                          <span className="text-xl font-extrabold block text-[#1e2229] mt-0.5">¥{cacXhs} / 人</span>
                        </div>
                      </div>
                      <p className="text-[11px] text-neutral-500 mt-3 leading-relaxed">
                        由于配置了“评论区自动截流”，成本控制在合理预期。建议追加20%流量曝光。
                      </p>
                    </div>

                    {/* Channel 2: Douyin */}
                    <div className="bg-[#f7f8fc] p-4 rounded-2xl border border-[#ecedfa] flex flex-col justify-between">
                      <div>
                        <div className="flex justify-between items-center">
                          <span className="text-sm font-bold">抖音短视频</span>
                          <span className={`text-xs px-2.5 py-0.5 rounded-full font-bold border ${
                            cacDy <= targetCAC 
                              ? 'bg-emerald-50 text-emerald-700 border-emerald-100' 
                              : 'bg-rose-50 text-rose-700 border-rose-100'
                          }`}>
                            {cacDy <= targetCAC ? '高度达标' : '高于阈值'}
                          </span>
                        </div>
                        <div className="mt-3">
                          <span className="text-xs text-neutral-400">折算单客成本 (CAC)</span>
                          <span className="text-xl font-extrabold block text-[#1e2229] mt-0.5">¥{cacDy} / 人</span>
                        </div>
                      </div>
                      <p className="text-[11px] text-neutral-500 mt-3 leading-relaxed">
                        {cacDy <= targetCAC 
                          ? '短视频节奏良好，保持节奏。' 
                          : '短视频制作成本偏高且线索零星。建议替换为热点-产品嫁接推荐内容，减少非目标群体投送。'}
                      </p>
                    </div>

                    {/* Channel 3: WeChat PM */}
                    <div className="bg-[#f7f8fc] p-4 rounded-2xl border border-[#ecedfa] flex flex-col justify-between">
                      <div>
                        <div className="flex justify-between items-center">
                          <span className="text-sm font-bold">微信私域引流</span>
                          <span className={`text-xs px-2.5 py-0.5 rounded-full font-bold border ${
                            cacWx <= targetCAC 
                              ? 'bg-emerald-50 text-emerald-700 border-emerald-100' 
                              : 'bg-rose-50 text-rose-700 border-rose-100'
                          }`}>
                            {cacWx <= targetCAC ? '高度达标' : '高于阈值'}
                          </span>
                        </div>
                        <div className="mt-3">
                          <span className="text-xs text-neutral-400">折算单客成本 (CAC)</span>
                          <span className="text-xl font-extrabold block text-[#1e2229] mt-0.5">¥{cacWx} / 人</span>
                        </div>
                      </div>
                      <p className="text-[11px] text-neutral-500 mt-3 leading-relaxed">
                        私域承接流程打通，添加个人微信的漏斗转化率良好，表现健康。
                      </p>
                    </div>

                    {/* Channel 4: WeChat Feed */}
                    <div className="bg-[#f7f8fc] p-4 rounded-2xl border border-[#ecedfa] flex flex-col justify-between">
                      <div>
                        <div className="flex justify-between items-center">
                          <span className="text-sm font-bold">朋友圈广告投流</span>
                          <span className={`text-xs px-2.5 py-0.5 rounded-full font-bold border ${
                            cacWechatFeed <= targetCAC 
                              ? 'bg-emerald-50 text-emerald-700 border-emerald-100' 
                              : 'bg-rose-50 text-rose-700 border-rose-100'
                          }`}>
                            {cacWechatFeed <= targetCAC ? '高度达标' : '高于阈值'}
                          </span>
                        </div>
                        <div className="mt-3">
                          <span className="text-xs text-neutral-400">折算单客成本 (CAC)</span>
                          <span className="text-xl font-extrabold block text-[#1e2229] mt-0.5">¥{cacWechatFeed} / 人</span>
                        </div>
                      </div>
                      <p className="text-[11px] text-neutral-500 mt-3 leading-relaxed">
                        {cacWechatFeed <= targetCAC 
                          ? '广告定向较为精准，转化稳定。' 
                          : '单客成本严重超限，主要由于高跳出率与素材老化。AI建议立即暂停此项广告，重新设计。'}
                      </p>
                    </div>
                  </div>
                </div>

                <div className="bg-amber-50 text-amber-800 border border-amber-200 p-4 rounded-2xl flex items-start gap-3 text-xs leading-relaxed">
                  <AlertCircle size={18} className="text-amber-600 shrink-0 mt-0.5" />
                  <div>
                    <span className="font-bold">PRD 2.0 自动复盘建议：</span>
                    对于低于平均成本的爆款内容（如微信私域、小红书图文），应利用 <strong>增长执行舱</strong> 将核心卖点一键复用；对于成本超限渠道，建议先在 <strong>增长智库</strong> 学习其合规与防封路径后再重启。
                  </div>
                </div>
              </div>
            </motion.div>
          )}

          {activeTab === 'iteration' && (
            <motion.div
              key="iteration"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              className="space-y-6"
            >
              <div className="bg-white rounded-3xl p-6 md:p-8 border border-[#ecedfa] shadow-sm space-y-6">
                <div className="flex items-center justify-between border-b border-[#ecedfa] pb-4">
                  <div className="flex items-center gap-2">
                    <Sparkles className="text-amber-500" size={18} />
                    <h3 className="font-bold text-base text-[#1e2229]">基于历史线索表现的下周策略微调</h3>
                  </div>
                  <span className="text-xs text-neutral-400 font-mono">周度自动化更新</span>
                </div>

                <div className="space-y-4">
                  <div className="border border-neutral-100 rounded-2xl p-4 hover:border-blue-100 transition-all space-y-3">
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-bold text-[#0050cb] bg-blue-50 px-2.5 py-1 rounded-md border border-blue-100">
                        策略调整 #1
                      </span>
                      <span className="text-xs text-neutral-400 font-semibold flex items-center gap-1">
                        预计提效：+25%
                      </span>
                    </div>
                    <h4 className="font-bold text-[#1e2229] text-sm md:text-base">优化资源占比：调高小红书投入，调减抖音高跳出内容</h4>
                    <p className="text-xs md:text-sm text-[#424656] leading-relaxed">
                      本周归因显示，小红书图文类内容的CAC表现（¥233）显著优于抖音（¥520）。主要由于视频需要二次编辑而小红书长图互动率高。建议下周将精力占比微调：小红书由 35% 提升至 50%，抖音降低至 20%。
                    </p>
                  </div>

                  <div className="border border-neutral-100 rounded-2xl p-4 hover:border-blue-100 transition-all space-y-3">
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-bold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-md border border-emerald-100">
                        合规优化 #2
                      </span>
                      <span className="text-xs text-neutral-400 font-semibold flex items-center gap-1">
                        风控安全：安全无虞
                      </span>
                    </div>
                    <h4 className="font-bold text-[#1e2229] text-sm md:text-base">启动“合规双通道”私域承接引流法</h4>
                    <p className="text-xs md:text-sm text-[#424656] leading-relaxed">
                      检测到微信视频号引流转化率为8.2%最高，但直接在主页留微信存在20%限流隐患。建议下周全面在 <strong>增长执行舱</strong> 中开启 “合规预审” 功能，采用“小红书粉丝群二维码”与“企业微信一击触达”双通道承接，控制封号风险。
                    </p>
                  </div>

                  <div className="border border-neutral-100 rounded-2xl p-4 hover:border-blue-100 transition-all space-y-3">
                    <div className="flex items-center justify-between">
                      <span className="text-xs font-bold text-amber-700 bg-amber-50 px-2.5 py-1 rounded-md border border-amber-100">
                        内容迭代 #3
                      </span>
                      <span className="text-xs text-neutral-400 font-semibold flex items-center gap-1">
                        目标：获取更多精准流量
                      </span>
                    </div>
                    <h4 className="font-bold text-[#1e2229] text-sm md:text-base">对标竞品监控，增加3组“痛点矿工”爆款选题</h4>
                    <p className="text-xs md:text-sm text-[#424656] leading-relaxed">
                      基于评论区提取出客户对“找客户没效果”、“引流太繁琐”的真实呼声。建议下周创作 3 篇具有“痛点共鸣型”特性的外贸分享，AI总监已自动为您起草。
                    </p>
                  </div>
                </div>

                <div className="bg-[#ecedfa]/30 border border-[#ecedfa] p-5 rounded-3xl flex flex-col md:flex-row items-center justify-between gap-4">
                  <div className="text-left">
                    <span className="font-bold text-sm block text-[#1e2229]">是否授权 AI 按照此迭代方向，重新编排我的下周任务卡片？</span>
                    <span className="text-xs text-neutral-400 block mt-0.5">确认后，今日任务列表及成长进度条将自动关联更新</span>
                  </div>

                  <button 
                    onClick={() => {
                      alert("AI 已经自动帮您更新了工作台任务卡片，下周任务已成功装载！");
                    }}
                    className="bg-[#0050cb] hover:bg-[#003fb3] text-white font-bold text-xs px-5 py-3 rounded-full shrink-0 transition-all shadow-md"
                  >
                    授权一键采纳并装载
                  </button>
                </div>
              </div>
            </motion.div>
          )}
        </AnimatePresence>
      </main>
    </div>
  );
}

```

