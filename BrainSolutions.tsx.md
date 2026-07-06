# BrainSolutions\.tsx

```TypeScript
import { useState, FormEvent } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  Home,
  Search, 
  Settings, 
  Plus, 
  Cpu, 
  FileText, 
  Check, 
  Trash2, 
  Sparkles,
  RefreshCw,
  User,
  Volume2,
  FolderHeart,
  Save,
  CheckCircle2,
  AlertCircle
} from 'lucide-react';
import { PageId, ContentAsset } from '../types';

interface BrainSolutionsProps {
  onGoBack: () => void;
  onGoHome: () => void;
}

export default function BrainSolutions({ onGoBack, onGoHome }: BrainSolutionsProps) {
  // Sidebar tabs: 'dna' | 'persona' | 'voice' | 'assets'
  const [activeTab, setActiveTab] = useState<'dna' | 'persona' | 'voice' | 'assets'>('dna');
  
  // Content Assets state
  const [assets, setAssets] = useState<ContentAsset[]>([
    { id: '1', title: '2024 春季新品推广文案 - 极简主义系列', keywords: ['穿搭', '极简'], platform: '小红书', date: '2026-03-20', usageCount: 142 },
    { id: '2', title: '客户异议处理标准话术 v2.1', keywords: ['话术', '高转化'], platform: '全渠道', date: '2026-03-18', usageCount: 856 },
    { id: '3', title: '欧美外贸开发信模板 - 优雅奢华风', keywords: ['外贸', 'B2B'], platform: '邮件', date: '2026-03-15', usageCount: 320 },
    { id: '4', title: '春季职场通勤穿搭爆款脚本', keywords: ['小红书', '爆款'], platform: '小红书', date: '2026-03-12', usageCount: 411 },
  ]);

  // Brand DNA States
  const [cvp, setCvp] = useState('外贸精品女装，极致性价比，主打轻法式浪漫主义与干练通勤相碰撞，契合大都市新女性。');
  const [brandStory, setBrandStory] = useState('源自沿海优质出口服装工厂供应链，致力于为全球买手提供最舒适耐穿、风格鲜明的精剪霓裳。');
  const [isSaving, setIsSaving] = useState(false);

  // User Personas States (from PRD)
  const [personas, setPersonas] = useState([
    { id: '1', name: '迷茫新手（外贸女装博主）', age: '24-28岁', activePlatform: '小红书', painPoints: '运营方法完全缺失，白号不知道如何破冷启动，内容流量差', need: '陪跑/带教、简单可复制的多渠道分发动作' },
    { id: '2', name: '焦虑获客人（B2B跨境工厂主）', age: '35-45岁', activePlatform: '领英、海外社媒、独立站', painPoints: '询盘流量严重匮乏，客源获取成本奇高，不懂平台算法偏好', need: '低成本低难度获取精准线索、合规安全的私域承接路径' },
    { id: '3', name: '效率追求者（自媒体运营团队）', age: '22-30岁', activePlatform: '抖音、视频号、公众号', painPoints: '多平台发内容占用极多人工，缺乏一源多用的自动化工作流', need: '核心卖点一键生成图文/短视频脚本并自动检测违规词' }
  ]);

  // Brand Voice State
  const [selectedVoice, setSelectedVoice] = useState('专业理性/重干货');
  const [sampleText, setSampleText] = useState('通过我们的多渠道AI询盘拦截矩阵，只需一个核心卖点，即可自动分发至五大公私域渠道，将获客成本（CAC）压缩至行业平均线以下30%...');

  // State for adding assets
  const [newAssetTitle, setNewAssetTitle] = useState('');
  const [newAssetPlatform, setNewAssetPlatform] = useState('小红书');

  const handleSaveDNA = () => {
    setIsSaving(true);
    setTimeout(() => {
      setIsSaving(false);
      alert('品牌基因更新并保存成功！AI将同步学习并应用到内容工坊（Content Studio）。');
    }, 1000);
  };

  const handleSaveVoice = () => {
    setIsSaving(true);
    setTimeout(() => {
      setIsSaving(false);
      alert(`已成功将品牌语调设定为【${selectedVoice}】！AI总监已完成语调微调与对齐。`);
    }, 1000);
  };

  const handleAddAsset = (e: FormEvent) => {
    e.preventDefault();
    if (!newAssetTitle.trim()) return;
    const newAsset: ContentAsset = {
      id: Date.now().toString(),
      title: newAssetTitle,
      keywords: ['自定义', '新资产'],
      platform: newAssetPlatform,
      date: new Date().toISOString().split('T')[0],
      usageCount: 0
    };
    setAssets([newAsset, ...assets]);
    setNewAssetTitle('');
    alert('新营销资产已成功上传并关联入库！');
  };

  const handleDeleteAsset = (id: string) => {
    if (confirm('确认要移除此项内容资产吗？')) {
      setAssets(assets.filter(a => a.id !== id));
    }
  };

  return (
    <div id="brain-root" className="bg-[#f3f5fa] min-h-screen text-[#191b24] font-sans pb-12 selection:bg-[#0050cb]/20">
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
            <span className="font-bold text-lg text-[#0050cb]">GrowthPulse Brain 品牌脑基座</span>
          </div>

          <div className="flex items-center gap-6">
            <span className="text-xs bg-amber-50 text-amber-700 px-3 py-1 rounded-full border border-amber-200 font-semibold flex items-center gap-1">
              <Sparkles size={13} className="text-amber-500" />
              PRD 2.0 知识库对齐
            </span>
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
      </header>

      {/* Main Body Grid */}
      <main className="max-w-7xl mx-auto px-6 py-8">
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
          
          {/* Left Sidebar (3 cols) */}
          <div className="lg:col-span-3 space-y-4">
            <div className="bg-white p-5 rounded-3xl border border-[#c2c6d8]/30 shadow-sm">
              <span className="text-[10px] font-bold text-neutral-400 uppercase tracking-wider block mb-4 px-3">营销资产底座</span>
              <nav className="space-y-1">
                {[
                  { id: 'dna', label: '🧬 品牌基因 (DNA)' },
                  { id: 'persona', label: '👤 用户画像 (Personas)' },
                  { id: 'voice', label: '🗣️ 品牌语调 (Tone)' },
                  { id: 'assets', label: '📦 内容资产库 (Assets)' },
                ].map((item) => (
                  <button
                    key={item.id}
                    onClick={() => setActiveTab(item.id as any)}
                    className={`w-full text-left px-4 py-3 text-xs font-bold rounded-2xl transition-all ${
                      activeTab === item.id 
                        ? 'bg-[#0050cb] text-white shadow-md' 
                        : 'text-[#424656] hover:bg-[#ecedfa]/40 hover:text-[#0050cb]'
                    }`}
                  >
                    {item.label}
                  </button>
                ))}
              </nav>
            </div>

            {/* Quick stats box */}
            <div className="bg-[#0050cb] text-white p-6 rounded-3xl shadow-md space-y-4 relative overflow-hidden group">
              <div className="absolute right-0 bottom-0 w-24 h-24 bg-white/10 rounded-full blur-xl pointer-events-none"></div>
              <h4 className="text-xs font-bold uppercase tracking-widest text-white/80">基座智力指数</h4>
              <div className="flex items-baseline gap-1.5">
                <span className="text-3xl font-extrabold">98.5</span>
                <span className="text-[10px] text-white/60">深度训练</span>
              </div>
              <p className="text-[11px] text-white/70 leading-relaxed">
                当前品牌DNA、目标受众画像与品牌语调已在后台安全绑定。每次进行一源多用内容生成时，系统都将基于此模型自适应适配。
              </p>
            </div>
          </div>

          {/* Right Main Panel (9 cols) */}
          <div className="lg:col-span-9 space-y-6">
            
            {/* Header Description */}
            <div className="bg-white p-6 md:p-8 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
              <div className="space-y-1">
                <h2 className="text-xl md:text-2xl font-extrabold tracking-tight">GrowthPulse Brain 智能基座</h2>
                <p className="text-xs text-[#424656]">将品牌核心DNA注入AI大模型。拒绝产出千篇一律的无意义“AI文案”，做真正懂你、懂客户、懂合规的智能团队。</p>
              </div>
              <span className="px-3.5 py-1.5 bg-emerald-50 text-emerald-700 text-xs font-bold rounded-full border border-emerald-100 flex items-center gap-1 shrink-0">
                <span className="w-2 h-2 bg-emerald-500 rounded-full animate-ping"></span>
                <span>智基已关联 Content Studio</span>
              </span>
            </div>

            <AnimatePresence mode="wait">
              {/* Tab 1: DNA */}
              {activeTab === 'dna' && (
                <motion.div 
                  key="dna"
                  initial={{ opacity: 0, y: 10 }}
                  animate={{ opacity: 1, y: 0 }}
                  exit={{ opacity: 0 }}
                  className="grid grid-cols-1 md:grid-cols-12 gap-6"
                >
                  {/* Left Column: DNA settings */}
                  <div className="md:col-span-7 bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm space-y-6">
                    <div className="flex justify-between items-center pb-4 border-b border-neutral-100">
                      <div className="space-y-0.5">
                        <h3 className="text-base font-bold text-[#1e2229]">品牌基因基础设置</h3>
                        <p className="text-xs text-[#424656]">定义您的产品核心价值、卖点及供应链底蕴</p>
                      </div>
                      
                      <div className="flex items-center gap-1.5">
                        <span className="text-xs font-bold text-emerald-600">85% 完备</span>
                        <div className="w-10 h-2 bg-neutral-100 rounded-full overflow-hidden border border-neutral-200">
                          <div className="h-full bg-emerald-500" style={{ width: '85%' }}></div>
                        </div>
                      </div>
                    </div>

                    <div className="space-y-4">
                      <div className="space-y-2">
                        <label className="text-xs font-bold text-neutral-700 block">品牌核心价值主张 (CVP)</label>
                        <textarea 
                          rows={3}
                          value={cvp}
                          onChange={(e) => setCvp(e.target.value)}
                          placeholder="例如：主打极致性价比、轻奢奢华通勤女装..."
                          className="w-full bg-neutral-50 focus:bg-white text-xs px-3.5 py-3 rounded-xl border border-neutral-200 focus:border-[#0050cb]/40 outline-none font-medium transition-colors resize-none leading-relaxed"
                        />
                      </div>

                      <div className="space-y-2">
                        <label className="text-xs font-bold text-neutral-700 block">品牌传承故事 / 独特卖点 / 供应链背书</label>
                        <textarea 
                          rows={3}
                          value={brandStory}
                          onChange={(e) => setBrandStory(e.target.value)}
                          placeholder="阐明供应链优势、材料工艺、出口品质等..."
                          className="w-full bg-neutral-50 focus:bg-white text-xs px-3.5 py-3 rounded-xl border border-neutral-200 focus:border-[#0050cb]/40 outline-none font-medium transition-colors resize-none leading-relaxed"
                        />
                      </div>
                    </div>

                    <div className="pt-4 border-t border-neutral-100 flex justify-between items-center">
                      <span className="text-[10px] text-neutral-400 font-semibold">最后更新：刚刚</span>
                      <button 
                        onClick={handleSaveDNA}
                        disabled={isSaving}
                        className="px-5 py-2.5 bg-[#0050cb] hover:bg-[#003fa4] text-white text-xs font-bold rounded-xl shadow-sm transition-all flex items-center gap-1.5 active:scale-95 disabled:opacity-50"
                      >
                        {isSaving ? <RefreshCw className="animate-spin" size={12} /> : <Save size={12} />}
                        <span>更新品牌 DNA</span>
                      </button>
                    </div>
                  </div>

                  {/* Right Column: Mini content assets list */}
                  <div className="md:col-span-5 bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm flex flex-col justify-between">
                    <div>
                      <div className="flex justify-between items-center pb-4 border-b border-neutral-100 mb-4">
                        <div className="space-y-0.5">
                          <h3 className="text-sm font-bold text-[#1e2229]">内容资产联动</h3>
                          <p className="text-xs text-[#424656]">已启用的爆款素材库</p>
                        </div>
                      </div>

                      <div className="space-y-3 max-h-[220px] overflow-y-auto pr-1">
                        {assets.map((asset) => (
                          <div key={asset.id} className="p-3 bg-neutral-50 border border-neutral-200/50 rounded-xl space-y-1.5 text-xs">
                            <div className="flex justify-between gap-2">
                              <span className="font-bold text-[#191b24] truncate flex-1">{asset.title}</span>
                              <span className="bg-[#ecedfa] text-[#0050cb] px-1.5 py-0.5 rounded text-[9px] font-bold shrink-0">{asset.platform}</span>
                            </div>
                            <div className="flex justify-between text-[10px] text-neutral-400 font-semibold">
                              <span>最后调用：{asset.date}</span>
                              <span>获客量：{asset.usageCount}人</span>
                            </div>
                          </div>
                        ))}
                      </div>
                    </div>

                    <button 
                      onClick={() => setActiveTab('assets')}
                      className="w-full py-2.5 mt-4 bg-neutral-50 hover:bg-neutral-100 border border-dashed border-neutral-300 text-neutral-500 font-bold text-xs rounded-xl transition-all"
                    >
                      前往大资产库上传 / 管理
                    </button>
                  </div>
                </motion.div>
              )}

              {/* Tab 2: Persona */}
              {activeTab === 'persona' && (
                <motion.div 
                  key="persona"
                  initial={{ opacity: 0, y: 10 }}
                  animate={{ opacity: 1, y: 0 }}
                  exit={{ opacity: 0 }}
                  className="space-y-6"
                >
                  <div className="bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm space-y-4">
                    <div className="flex items-center justify-between border-b border-neutral-100 pb-4">
                      <div>
                        <h3 className="text-base font-bold text-[#1e2229]">PRD 核心用户画像 (Persona) 配置</h3>
                        <p className="text-xs text-neutral-400 mt-0.5">AI 在创作、诊断及提供情报时，将自动锚定并匹配以下真实群体的心理与痛点模型</p>
                      </div>
                      <button 
                        onClick={() => {
                          const name = prompt('请输入新画像名称及主要特征:');
                          if (name) {
                            setPersonas([...personas, {
                              id: Date.now().toString(),
                              name,
                              age: '25-40岁',
                              activePlatform: '小红书 / 抖音',
                              painPoints: '缺乏体系，获客转化极差',
                              need: '可落地、低门槛的智能工作流辅助'
                            }]);
                            alert('新增目标受众画像成功！');
                          }
                        }}
                        className="bg-[#0050cb] hover:bg-[#003fa4] text-white text-xs font-bold px-3 py-1.5 rounded-xl flex items-center gap-1"
                      >
                        <Plus size={14} />
                        <span>添加画像</span>
                      </button>
                    </div>

                    <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                      {personas.map((per) => (
                        <div key={per.id} className="border border-neutral-100 hover:border-blue-100 rounded-2xl p-4 space-y-3 text-xs bg-neutral-50/50 hover:bg-white transition-all flex flex-col justify-between">
                          <div className="space-y-2">
                            <div className="flex justify-between items-start">
                              <span className="font-bold text-sm text-[#0050cb] block">{per.name}</span>
                              <button 
                                onClick={() => setPersonas(personas.filter(p => p.id !== per.id))}
                                className="text-neutral-300 hover:text-rose-600 transition-all p-0.5"
                                title="删除画像"
                              >
                                <Trash2 size={12} />
                              </button>
                            </div>
                            <div className="flex flex-wrap gap-2 text-[10px] font-semibold text-neutral-400">
                              <span>年龄：{per.age}</span>
                              <span>·</span>
                              <span>阵地：{per.activePlatform}</span>
                            </div>
                            <div className="space-y-1">
                              <span className="font-bold text-rose-700 block text-[11px]">主要痛点 (Pain Point):</span>
                              <p className="text-neutral-500 leading-relaxed text-[11px]">{per.painPoints}</p>
                            </div>
                            <div className="space-y-1">
                              <span className="font-bold text-emerald-700 block text-[11px]">最迫切诉求 (Needs):</span>
                              <p className="text-neutral-500 leading-relaxed text-[11px]">{per.need}</p>
                            </div>
                          </div>
                          
                          <div className="pt-2 border-t border-neutral-100/60 mt-2 text-center">
                            <span className="bg-blue-50 text-[#0050cb] px-2 py-0.5 rounded text-[9px] font-bold">
                              🎯 痛点库智能检索中
                            </span>
                          </div>
                        </div>
                      ))}
                    </div>
                  </div>
                </motion.div>
              )}

              {/* Tab 3: Brand Tone */}
              {activeTab === 'voice' && (
                <motion.div 
                  key="voice"
                  initial={{ opacity: 0, y: 10 }}
                  animate={{ opacity: 1, y: 0 }}
                  exit={{ opacity: 0 }}
                  className="bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm space-y-6"
                >
                  <div className="border-b border-neutral-100 pb-4">
                    <h3 className="text-base font-bold text-[#1e2229]">🗣️ 品牌语调 (Brand Tone) 深度建模</h3>
                    <p className="text-xs text-neutral-400 mt-0.5">配置您的写作语言风格，保证 AI 生成的内容不带“机械味”或“公文腔”，完美贴合品牌调性</p>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div className="space-y-4">
                      <span className="text-xs font-bold text-neutral-700 block">选择基础调性模型</span>
                      <div className="grid grid-cols-2 gap-2.5">
                        {[
                          { name: '专业理性/重干货', desc: '适合 B2B 外贸开发信及行业深度长文' },
                          { name: '情感共鸣/重态度', desc: '适合小红书穿搭、生活方式图文' },
                          { name: '快节奏口播/重钩子', desc: '适合抖音高爆款引流短视频脚本' },
                          { name: '轻快有趣/重成交', desc: '适合私域社群互动、朋友圈信任维护' }
                        ].map((v) => (
                          <button
                            key={v.name}
                            type="button"
                            onClick={() => setSelectedVoice(v.name)}
                            className={`p-3 text-left rounded-xl border text-xs font-bold transition-all ${
                              selectedVoice === v.name 
                                ? 'border-[#0050cb] bg-blue-50/40 text-[#0050cb]' 
                                : 'border-neutral-200 hover:border-neutral-300 text-neutral-600'
                            }`}
                          >
                            <span>{v.name}</span>
                            <span className="block text-[10px] text-neutral-400 font-medium mt-1 leading-normal">{v.desc}</span>
                          </button>
                        ))}
                      </div>
                    </div>

                    <div className="space-y-4">
                      <label className="text-xs font-bold text-neutral-700 block">上传代表性过往文案样本（AI 自主学习）</label>
                      <textarea
                        rows={5}
                        value={sampleText}
                        onChange={(e) => setSampleText(e.target.value)}
                        placeholder="请在此粘贴 1-2 篇您过去成效卓越、语气舒适的原创文案。AI 总监将深度剖析其中的遣词造句习惯..."
                        className="w-full bg-neutral-50 focus:bg-white text-xs px-3.5 py-3 rounded-xl border border-neutral-200 focus:border-[#0050cb]/40 outline-none font-medium transition-colors resize-none leading-relaxed"
                      />
                      <span className="text-[10px] text-neutral-400 block">注：此样本仅在本地及专属安全容器中进行学习，符合数据保密规则。</span>
                    </div>
                  </div>

                  <div className="pt-4 border-t border-neutral-100 flex justify-between items-center">
                    <span className="text-[10px] text-neutral-400 font-semibold flex items-center gap-1">
                      <CheckCircle2 size={12} className="text-emerald-600" />
                      语调模型已同步至 Growth Execution 增长执行舱
                    </span>
                    <button 
                      onClick={handleSaveVoice}
                      className="px-6 py-2.5 bg-[#0050cb] hover:bg-[#003fa4] text-white text-xs font-bold rounded-xl shadow-sm transition-all flex items-center gap-1.5 active:scale-95"
                    >
                      <Volume2 size={12} />
                      <span>训练并校准此语调</span>
                    </button>
                  </div>
                </motion.div>
              )}

              {/* Tab 4: Content Assets */}
              {activeTab === 'assets' && (
                <motion.div 
                  key="assets"
                  initial={{ opacity: 0, y: 10 }}
                  animate={{ opacity: 1, y: 0 }}
                  exit={{ opacity: 0 }}
                  className="bg-white p-6 rounded-3xl border border-[#c2c6d8]/30 shadow-sm space-y-6"
                >
                  <div className="flex flex-wrap items-center justify-between gap-4 border-b border-neutral-100 pb-4">
                    <div>
                      <h3 className="text-base font-bold text-[#1e2229]">📦 内容资产库 (Content Assets Library)</h3>
                      <p className="text-xs text-neutral-400 mt-0.5">存储、管理已被市场验证的高转化脚本模板、常见客户异议Q&A及开发信模板</p>
                    </div>
                  </div>

                  {/* Add Asset Form */}
                  <form onSubmit={handleAddAsset} className="bg-neutral-50/50 p-4 rounded-2xl border border-neutral-200/60 grid grid-cols-1 md:grid-cols-3 gap-3.5 items-end text-xs">
                    <div className="space-y-1.5">
                      <label className="font-bold text-neutral-700 block">添加资产标题</label>
                      <input 
                        type="text" 
                        value={newAssetTitle}
                        onChange={(e) => setNewAssetTitle(e.target.value)}
                        placeholder="如：外贸开发信优雅奢华版模版..."
                        className="w-full bg-white border border-neutral-200 rounded-xl px-3 py-2 focus:outline-none focus:border-[#0050cb]"
                      />
                    </div>
                    
                    <div className="space-y-1.5">
                      <label className="font-bold text-neutral-700 block">适用发布平台</label>
                      <select 
                        value={newAssetPlatform}
                        onChange={(e) => setNewAssetPlatform(e.target.value)}
                        className="w-full bg-white border border-neutral-200 rounded-xl px-3 py-2 focus:outline-none focus:border-[#0050cb]"
                      >
                        <option value="小红书">小红书</option>
                        <option value="抖音">抖音</option>
                        <option value="视频号">视频号</option>
                        <option value="公众号">公众号</option>
                        <option value="全渠道">全渠道</option>
                        <option value="邮件">邮件/领英</option>
                      </select>
                    </div>

                    <button 
                      type="submit"
                      className="bg-[#0050cb] hover:bg-[#003fa4] text-white font-bold py-2.5 rounded-xl transition-all flex items-center justify-center gap-1.5"
                    >
                      <Plus size={14} />
                      <span>上传新资产</span>
                    </button>
                  </form>

                  {/* Assets Table */}
                  <div className="border border-neutral-100 rounded-2xl overflow-hidden text-xs">
                    <table className="w-full text-left border-collapse">
                      <thead>
                        <tr className="bg-[#f7f8fc] border-b border-neutral-100 text-[#424656] font-bold">
                          <th className="px-4 py-3">资产名称</th>
                          <th className="px-4 py-3 text-center">分发平台</th>
                          <th className="px-4 py-3">建立日期</th>
                          <th className="px-4 py-3">调用热度</th>
                          <th className="px-4 py-3 text-center">操作</th>
                        </tr>
                      </thead>
                      <tbody className="divide-y divide-neutral-100 font-medium">
                        {assets.map((asset) => (
                          <tr key={asset.id} className="hover:bg-blue-50/20 transition-all">
                            <td className="px-4 py-3.5 text-[#1e2229] font-bold">{asset.title}</td>
                            <td className="px-4 py-3.5 text-center">
                              <span className="bg-[#ecedfa] text-[#0050cb] px-2 py-0.5 rounded text-[10px] font-bold">
                                {asset.platform}
                              </span>
                            </td>
                            <td className="px-4 py-3.5 text-neutral-400 font-mono">{asset.date}</td>
                            <td className="px-4 py-3.5 font-bold text-[#0050cb] font-mono">{asset.usageCount} 次</td>
                            <td className="px-4 py-3.5 text-center">
                              <button
                                type="button"
                                onClick={() => handleDeleteAsset(asset.id)}
                                className="text-neutral-400 hover:text-rose-600 transition-colors p-1"
                                title="移除资产"
                              >
                                <Trash2 size={13} />
                              </button>
                            </td>
                          </tr>
                        ))}
                      </tbody>
                    </table>
                  </div>
                </motion.div>
              )}
            </AnimatePresence>
          </div>

        </div>
      </main>
    </div>
  );
}
```

