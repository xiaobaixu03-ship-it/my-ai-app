# DiagnosisWizard\.tsx

```XML
import { useState } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  ArrowRight, 
  ShieldAlert, 
  Sparkles, 
  CheckCircle, 
  BarChart3, 
  LineChart, 
  Play, 
  Home, 
  AlertCircle,
  UploadCloud,
  FileText,
  Trash2,
  Plus,
  Check,
  Globe,
  Database,
  Layers,
  FileCheck2,
  TrendingUp
} from 'lucide-react';
import { PageId } from '../types';

interface DiagnosisWizardProps {
  onNavigate: (page: PageId) => void;
  onGoBack: () => void;
  onGoHome: () => void;
}

export default function DiagnosisWizard({ onNavigate, onGoBack, onGoHome }: DiagnosisWizardProps) {
  const [step, setStep] = useState(1);
  const [industry, setIndustry] = useState('');
  const [product, setProduct] = useState('');
  const [stage, setStage] = useState('');
  const [bottlenecks, setBottlenecks] = useState<string[]>([]);
  const [isGenerating, setIsGenerating] = useState(false);
  const [showReport, setShowReport] = useState(false);

  // Step 5: 深度运营数据、账号与样本凭证
  const [productDetail, setProductDetail] = useState('我们自研并生产 100% 重磅天然桑蚕丝女装，定位为 25-35 岁的都市通勤白领，主打高性价比、通勤和日常兼顾的利落版型，售价区间为 399-799 元，核心技术优势在于防起皱微免烫面料工艺。');
  const [productDocs, setProductDocs] = useState<{name: string, size: string}[]>([
    { name: 'GrowthPulse_品牌主张与真丝产品册.pdf', size: '2.4 MB' }
  ]);
  const [selectedChannels, setSelectedChannels] = useState<string[]>(['xhs', 'dy']);
  const [channelData, setChannelData] = useState<Record<string, { nickname: string, followers: string, views: string }>>({
    xhs: { nickname: '张敏SOHO穿搭日常', followers: '5,200', views: '1,200' },
    dy: { nickname: '大山外贸真丝自营工厂', followers: '12,000', views: '4,500' },
    sph: { nickname: '张敏的主理人Vlog', followers: '850', views: '320' },
    gzh: { nickname: '敏姐老钱穿搭美学', followers: '1,500', views: '600' }
  });
  const [socialContentText, setSocialContentText] = useState('之前发过几篇“真丝日常清洗不皱”干货、小红书“极简冷冷风通勤穿搭”图文。单篇最高点赞 200，但是评论区引流到私域微信的人数很少，面临平台规则警告，不知道如何安全合理导流。');
  const [contentSamples, setContentSamples] = useState<{name: string, size: string}[]>([
    { name: '小红书首发图文排版草稿.jpg', size: '1.2 MB' },
    { name: '抖音穿搭口播脚本分镜表.xlsx', size: '48 KB' }
  ]);

  const handleSimulateAddDoc = () => {
    const defaultDocs = [
      { name: '产品物料及核心优势解析.docx', size: '156 KB' },
      { name: '2026早春面料规格与检测书.pdf', size: '1.8 MB' },
      { name: '产品企划书V1_最新版.pptx', size: '4.5 MB' }
    ];
    // Find first one not added yet
    const nextDoc = defaultDocs.find(d => !productDocs.some(pd => pd.name === d.name));
    if (nextDoc) {
      setProductDocs([...productDocs, nextDoc]);
    } else {
      const randomId = Math.floor(Math.random() * 100);
      setProductDocs([...productDocs, { name: `自定义上传产品特征凭证_${randomId}.pdf`, size: '1.2 MB' }]);
    }
  };

  const handleSimulateAddSample = () => {
    const defaultSamples = [
      { name: '竞品面料对比视频样片_剪辑版.mp4', size: '24.2 MB' },
      { name: '小红书高流量排版截图.jpg', size: '840 KB' },
      { name: '主理人口播脚本大纲.docx', size: '32 KB' }
    ];
    const nextSample = defaultSamples.find(s => !contentSamples.some(cs => cs.name === s.name));
    if (nextSample) {
      setContentSamples([...contentSamples, nextSample]);
    } else {
      const randomId = Math.floor(Math.random() * 100);
      setContentSamples([...contentSamples, { name: `社交媒体发布草案素材_${randomId}.jpg`, size: '1.1 MB' }]);
    }
  };

  const handleRemoveDoc = (name: string) => {
    setProductDocs(productDocs.filter(d => d.name !== name));
  };

  const handleRemoveSample = (name: string) => {
    setContentSamples(contentSamples.filter(s => s.name !== name));
  };

  const toggleChannel = (channelId: string) => {
    if (selectedChannels.includes(channelId)) {
      setSelectedChannels(selectedChannels.filter(c => c !== channelId));
    } else {
      setSelectedChannels([...selectedChannels, channelId]);
    }
  };

  const handleUpdateChannelData = (channelId: string, field: 'nickname' | 'followers' | 'views', value: string) => {
    setChannelData(prev => ({
      ...prev,
      [channelId]: {
        ...prev[channelId],
        [field]: value
      }
    }));
  };

  const industries = [
    { id: 'foreign_trade', label: '外贸 SOHO', desc: '独立外贸人、B2B跨境批发与外贸询盘' },
    { id: 'ecommerce', label: '跨境/本土电商', desc: '跨境店群、DTC品牌、国内主流电商平台' },
    { id: 'local_business', label: '本地生活/实体零售', desc: '餐饮、烘焙、美容美发、同城到店引流' },
    { id: 'knowledge_ip', label: '知识付费/个人IP', desc: '咨询顾问、课程、社群圈子与个人博主' },
    { id: 'other', label: '其他中小企业', desc: '各类服务业或轻资产创业主体' }
  ];

  const stages = [
    { id: 'cold_start', label: '0-1 冷启动期', desc: '缺乏基础粉丝与流量，没有稳定的获客渠道，面临方法论缺失' },
    { id: 'growth', label: '1-10 快速增长期', desc: '有基础内容积累，但获客成本高、人手有限，渴求自动化提效' },
    { id: 'scale', label: '10-100 规模化期', desc: '业务模式已成型，需要矩阵化分发、精确线索归因与投流优化' }
  ];

  const allBottlenecks = [
    { id: 'leads', label: '缺客源（获客焦虑）', desc: '曝光量低，没有源源不断的客户线索，不懂如何高效获客' },
    { id: 'content', label: '缺内容（流量内容困惑）', desc: '选题枯竭，不会写高互动文案，做内容耗时且没有正向反馈' },
    { id: 'conversion', label: '缺转化（转化路径卡点）', desc: '点击量高但私域添加率、询盘率低，关键承接链路存在漏斗流失' },
    { id: 'compliance', label: '缺合规（平台规则担忧）', desc: '经常被平台警告或限流，不清楚视频号、小红书引流微信的最新规则' },
    { id: 'roi', label: 'ROI不清（渠道归因模糊）', desc: '不清楚究竟是哪条内容、哪个渠道带来了精准客户，无法科学分配预算' }
  ];

  const toggleBottleneck = (id: string) => {
    if (bottlenecks.includes(id)) {
      setBottlenecks(bottlenecks.filter(b => b !== id));
    } else {
      setBottlenecks([...bottlenecks, id]);
    }
  };

  const handleNext = () => {
    if (step < 5) {
      setStep(step + 1);
    } else {
      setIsGenerating(true);
      setTimeout(() => {
        setIsGenerating(false);
        setShowReport(true);
      }, 2500);
    }
  };

  const handlePrev = () => {
    if (step > 1) {
      setStep(step - 1);
    } else {
      onGoBack();
    }
  };

  const getReportData = () => {
    const selectedInd = industries.find(i => i.id === industry)?.label || '中小企业';
    const isCold = stage === 'cold_start';
    
    // Customize roadmap based on selections
    return {
      title: `${selectedInd} · 智能诊断报告与策略蓝图`,
      stageLabel: stages.find(s => s.id === stage)?.label || '冷启动期',
      bottleneckLabels: bottlenecks.map(b => allBottlenecks.find(ab => ab.id === b)?.label.split('（')[0] || b),
      scores: {
        content: isCold ? 45 : 75,
        leads: bottlenecks.includes('leads') ? 35 : 68,
        conversion: bottlenecks.includes('conversion') ? 40 : 70,
        compliance: bottlenecks.includes('compliance') ? 50 : 80,
      },
      conclusion: bottlenecks.includes('leads') 
        ? `针对您的产品【${product}】，AI 诊断模型结合您提交的深度产品手册及渠道存量数据（${selectedChannels.map(c => channelData[c]?.nickname || c).join(' / ')}）综合研判，当前核心症结在于【缺乏低成本获客拦截路径】。虽然当前渠道有一定基础，但获客路径未形成闭环。建议立即启动“评论区截流”与“合规私域转化”双轮驱动，构建每日获客 SOP。`
        : `针对您的产品【${product}】，AI 诊断模型在研读了您的最新产品细节描述并深度比对已有的内容样本后发现，当前核心症结在于【内容精度与平台算法推荐不匹配】。目标受众的痛点深度分析未精准落实到文案中，导致互动率较低。建议进行 Brand Voice 品牌语调学习，输出痛点共鸣型高权重矩阵。`,
      roadmap: [
        {
          week: '第一周：基建与合规规避',
          actions: [
            '利用 品牌脑基座（Brain） 学习产品卖点，沉淀企业品牌基因与品牌语调（Tone）。',
            '配置小红书/抖音等账号基础档案，排除限流敏感词，建立合规安全的私域承接路径。'
          ]
        },
        {
          week: '第二周：热点与竞品拦截',
          actions: [
            '利用 增长情报局 监控10个对标竞品，提取爆款选题结构与爆款词汇。',
            '使用“痛点矿工”在评论区提取精准客户最关心的Top3真实问题，转化为内容灵感。'
          ]
        },
        {
          week: '第三周：一源多用内容矩阵',
          actions: [
            '在 增长执行舱 输入一个核心卖点，自动化一键生成小红书图文与抖音短视频脚本（一源多用）。',
            '进行内容合规预审，发布至多渠道拦截自然流量。'
          ]
        },
        {
          week: '第四周：数据归因与策略微调',
          actions: [
            '通过 增长复盘仪 绑定线索，归因最有效的内容渠道。',
            '动态计算渠道ROI，淘汰低效投入，优化高意向询盘客户的承接话术。'
          ]
        }
      ],
      recommendedPlaybook: bottlenecks.includes('leads') 
        ? '外贸SOHO全天候低成本询盘拦截矩阵' 
        : '多平台高意向知识IP获客与自动化转化方案'
    };
  };

  const report = getReportData();

  return (
    <div className="min-h-screen bg-[#f7f8fc] text-[#1e2229] font-sans">
      {/* Header */}
      <header className="sticky top-0 z-40 bg-white border-b border-[#ecedfa] px-6 py-4 flex items-center justify-between shadow-sm">
        <div className="flex items-center gap-3">
          <button 
            onClick={onGoHome}
            className="p-2 hover:bg-[#ecedfa] text-[#424656] hover:text-[#0050cb] rounded-full transition-all flex items-center gap-1 text-sm font-semibold"
            title="回到首页"
          >
            <Home size={18} />
            <span>首页</span>
          </button>
          <div className="h-4 w-px bg-neutral-200"></div>
          <span className="font-bold text-lg text-[#0050cb] flex items-center gap-1.5">
            <Sparkles size={20} className="text-amber-500 animate-spin" style={{ animationDuration: '3s' }} />
            1分钟智能增长问诊
          </span>
        </div>
        
        <div className="hidden md:flex items-center gap-2">
          <span className="text-xs bg-amber-50 text-amber-700 px-3 py-1 rounded-full border border-amber-200 font-semibold flex items-center gap-1">
            <AlertCircle size={14} />
            PRD 2.0 规范版
          </span>
        </div>
      </header>

      <main className="max-w-4xl mx-auto px-4 py-8 md:py-12">
        <AnimatePresence mode="wait">
          {/* Loading Transition */}
          {isGenerating && (
            <motion.div 
              key="generating"
              initial={{ opacity: 0, scale: 0.95 }}
              animate={{ opacity: 1, scale: 1 }}
              exit={{ opacity: 0 }}
              className="bg-white rounded-3xl p-12 text-center border border-[#ecedfa] shadow-xl flex flex-col items-center justify-center min-h-[450px]"
            >
              <div className="relative mb-6">
                <div className="w-20 h-20 border-4 border-t-[#0050cb] border-r-transparent border-b-transparent border-l-transparent rounded-full animate-spin"></div>
                <div className="w-16 h-16 border-4 border-b-[#e879f9] border-r-transparent border-t-transparent border-l-transparent rounded-full animate-spin absolute top-2 left-2 animate-reverse" style={{ animationDuration: '1.5s' }}></div>
                <Sparkles size={32} className="text-amber-500 absolute top-6 left-6 animate-pulse" />
              </div>
              <h3 className="text-2xl font-bold text-[#0050cb] mb-3">AI 诊断引擎正在为您建模...</h3>
              <p className="text-[#424656] max-w-md mx-auto text-sm leading-relaxed mb-6">
                我们正在基于您提供的【{industry}】行业背景及主营服务【{product}】，深度匹配 “诊断-情报-执行-复盘” 增长闭环模型，为您生成定制策略...
              </p>
              <div className="flex gap-2 items-center text-xs text-neutral-400 font-mono">
                <span className="w-1.5 h-1.5 bg-green-500 rounded-full animate-ping"></span>
                <span>正在加载1012条用户真实评论痛点数据库...</span>
              </div>
            </motion.div>
          )}

          {/* Diagnosis Report View */}
          {!isGenerating && showReport && (
            <motion.div
              key="report"
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              className="space-y-8"
            >
              {/* Report Header Card */}
              <div className="bg-gradient-to-r from-[#0050cb] to-[#4f46e5] rounded-3xl p-8 text-white shadow-xl relative overflow-hidden">
                <div className="absolute top-0 right-0 w-64 h-64 bg-white/5 rounded-full -mr-16 -mt-16 blur-2xl"></div>
                <div className="absolute bottom-0 left-0 w-48 h-48 bg-white/5 rounded-full -ml-16 -mb-16 blur-xl"></div>
                
                <div className="flex flex-wrap items-center justify-between gap-4 mb-4 relative z-10">
                  <span className="bg-white/20 text-white px-3 py-1 rounded-full text-xs font-bold tracking-wide backdrop-blur-sm">
                    GROWTH DIAGNOSIS REPORT
                  </span>
                  <span className="text-xs text-neutral-200">报告生成时间: {new Date().toLocaleDateString()}</span>
                </div>
                <h2 className="text-2xl md:text-3xl font-extrabold mb-4 relative z-10">{report.title}</h2>
                
                <div className="grid grid-cols-2 md:grid-cols-3 gap-4 border-t border-white/10 pt-4 relative z-10">
                  <div>
                    <div className="text-xs text-neutral-200">当前增长阶段</div>
                    <div className="font-bold text-sm md:text-base mt-1 text-amber-300">{report.stageLabel}</div>
                  </div>
                  <div>
                    <div className="text-xs text-neutral-200">主营业务/产品</div>
                    <div className="font-bold text-sm md:text-base mt-1">{product || '未设置'}</div>
                  </div>
                  <div className="col-span-2 md:col-span-1">
                    <div className="text-xs text-neutral-200">识别诊断漏斗瓶颈</div>
                    <div className="font-bold text-sm md:text-base mt-1 text-rose-300">
                      {report.bottleneckLabels.join(' & ') || '全部合规健康'}
                    </div>
                  </div>
                </div>
              </div>

              {/* Score and Core Diagnosis */}
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                {/* Visual Scores */}
                <div className="bg-white rounded-3xl p-6 border border-[#ecedfa] shadow-sm space-y-4">
                  <h3 className="font-bold text-[#1e2229] flex items-center gap-2">
                    <BarChart3 size={18} className="text-[#0050cb]" />
                    维度健康度分析
                  </h3>
                  <div className="space-y-3.5 pt-2">
                    <div>
                      <div className="flex justify-between text-xs font-semibold mb-1">
                        <span className="text-neutral-500">内容生产力</span>
                        <span className={`${report.scores.content < 60 ? 'text-rose-600' : 'text-emerald-600'}`}>
                          {report.scores.content}%
                        </span>
                      </div>
                      <div className="h-2 bg-neutral-100 rounded-full overflow-hidden">
                        <div 
                          className="h-full bg-blue-600 rounded-full transition-all duration-1000" 
                          style={{ width: `${report.scores.content}%` }}
                        ></div>
                      </div>
                    </div>

                    <div>
                      <div className="flex justify-between text-xs font-semibold mb-1">
                        <span className="text-neutral-500">自然获客力</span>
                        <span className={`${report.scores.leads < 60 ? 'text-rose-600' : 'text-emerald-600'}`}>
                          {report.scores.leads}%
                        </span>
                      </div>
                      <div className="h-2 bg-neutral-100 rounded-full overflow-hidden">
                        <div 
                          className="h-full bg-purple-600 rounded-full transition-all duration-1000" 
                          style={{ width: `${report.scores.leads}%` }}
                        ></div>
                      </div>
                    </div>

                    <div>
                      <div className="flex justify-between text-xs font-semibold mb-1">
                        <span className="text-neutral-500">私域转化效率</span>
                        <span className={`${report.scores.conversion < 60 ? 'text-rose-600' : 'text-emerald-600'}`}>
                          {report.scores.conversion}%
                        </span>
                      </div>
                      <div className="h-2 bg-neutral-100 rounded-full overflow-hidden">
                        <div 
                          className="h-full bg-amber-500 rounded-full transition-all duration-1000" 
                          style={{ width: `${report.scores.conversion}%` }}
                        ></div>
                      </div>
                    </div>

                    <div>
                      <div className="flex justify-between text-xs font-semibold mb-1">
                        <span className="text-neutral-500">平台安全/合规</span>
                        <span className={`${report.scores.compliance < 60 ? 'text-rose-600' : 'text-emerald-600'}`}>
                          {report.scores.compliance}%
                        </span>
                      </div>
                      <div className="h-2 bg-neutral-100 rounded-full overflow-hidden">
                        <div 
                          className="h-full bg-emerald-500 rounded-full transition-all duration-1000" 
                          style={{ width: `${report.scores.compliance}%` }}
                        ></div>
                      </div>
                    </div>
                  </div>

                  <div className="bg-blue-50 rounded-xl p-3 text-xs text-blue-700 leading-relaxed border border-blue-100">
                    💡 **诊断评注**：得分低于 60% 代表该板块处于高度焦虑状态，是阻碍当前增长的最主要因变量。
                  </div>
                </div>

                {/* Core Conclusion */}
                <div className="bg-white rounded-3xl p-6 border border-[#ecedfa] shadow-sm md:col-span-2 flex flex-col justify-between">
                  <div>
                    <h3 className="font-bold text-[#1e2229] flex items-center gap-2 mb-3">
                      <ShieldAlert size={18} className="text-[#0050cb]" />
                      AI 诊断结论及痛点破局点
                    </h3>
                    <div className="text-sm text-[#424656] leading-relaxed bg-[#f7f8fc] p-4 rounded-2xl border border-[#ecedfa]">
                      {report.conclusion}
                    </div>
                  </div>

                  <div className="mt-4 pt-4 border-t border-[#ecedfa] flex flex-wrap items-center justify-between gap-3 text-xs">
                    <span className="text-[#424656] font-semibold">推荐配套智库 (Playbook) :</span>
                    <span className="bg-[#ecedfa] text-[#0050cb] font-bold px-3 py-1 rounded-full border border-blue-100">
                      🎯 {report.recommendedPlaybook}
                    </span>
                  </div>
                </div>
              </div>

              {/* Objective Diagnosis Evidence Verification Card */}
              <div className="bg-white rounded-3xl p-6 border border-[#ecedfa] shadow-sm space-y-6 animate-fadeIn">
                <div className="flex flex-col md:flex-row md:items-center justify-between border-b border-neutral-100 pb-4 gap-2">
                  <div className="space-y-1">
                    <h3 className="font-bold text-base text-[#1e2229] flex items-center gap-2">
                      <FileCheck2 size={20} className="text-emerald-600 animate-pulse" />
                      诊断科学支撑：已审验的客观运营特征与数据凭证
                    </h3>
                    <p className="text-xs text-neutral-500">
                      （AI 引擎基于您在第五步提交的材料，建立深度多维交叉验证，校准算法漏斗偏好）
                    </p>
                  </div>
                  <span className="self-start md:self-center text-[11px] bg-emerald-50 text-emerald-700 border border-emerald-200 px-3 py-1 rounded-full font-bold flex items-center gap-1 shrink-0">
                    <TrendingUp size={12} />
                    数据客观可信度：98% 深度审计通过
                  </span>
                </div>

                <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                  {/* Part 1: Product detail spec */}
                  <div className="bg-neutral-50/50 p-4.5 rounded-2xl border border-neutral-150/40 space-y-3 flex flex-col justify-between">
                    <div className="space-y-3">
                      <div className="flex items-center gap-2 text-xs font-bold text-neutral-700">
                        <Database size={14} className="text-indigo-600" />
                        <span>产品竞争优势声量 (Product DNA)</span>
                      </div>
                      <div className="p-3 bg-white rounded-xl border border-neutral-200/60 min-h-[90px] flex items-center">
                        <p className="text-xs text-[#424656] leading-relaxed line-clamp-4">
                          {productDetail || '未输入产品背景资料'}
                        </p>
                      </div>
                    </div>
                    <div className="space-y-1.5 pt-2 border-t border-dashed border-neutral-200">
                      <span className="text-[10px] text-neutral-400 font-bold block">深度研读的产品册凭证：</span>
                      {productDocs.length === 0 ? (
                        <span className="text-[10px] text-neutral-400 block italic">（未上传物料，使用基础文本算法）</span>
                      ) : (
                        <div className="space-y-1">
                          {productDocs.map((doc, idx) => (
                            <div key={idx} className="flex items-center justify-between bg-white px-2.5 py-1.5 rounded-lg border border-neutral-150 text-[10px]">
                              <span className="text-neutral-600 font-semibold truncate max-w-[130px] flex items-center gap-1">
                                <FileText size={10} className="text-indigo-600 shrink-0" />
                                {doc.name}
                              </span>
                              <span className="text-neutral-400 shrink-0 font-mono text-[9px]">{doc.size}</span>
                            </div>
                          ))}
                        </div>
                      )}
                    </div>
                  </div>

                  {/* Part 2: Accounts check */}
                  <div className="bg-neutral-50/50 p-4.5 rounded-2xl border border-neutral-150/40 space-y-3 flex flex-col justify-between">
                    <div className="space-y-3">
                      <div className="flex items-center gap-2 text-xs font-bold text-neutral-700">
                        <Globe size={14} className="text-teal-600" />
                        <span>渠道存量数据监测 (Channels Audit)</span>
                      </div>
                      
                      <div className="space-y-2 min-h-[90px] overflow-y-auto max-h-[160px]">
                        {selectedChannels.length === 0 ? (
                          <div className="text-center py-8 text-xs text-neutral-400">未绑定任何社交渠道数据</div>
                        ) : (
                          selectedChannels.map(cid => {
                            const platformNames: Record<string, string> = { xhs: '小红书', dy: '抖音', sph: '视频号', gzh: '公众号' };
                            const platformColors: Record<string, string> = { xhs: 'bg-red-50 text-red-600 border-red-150', dy: 'bg-neutral-900 text-white border-neutral-800', sph: 'bg-blue-50 text-blue-600 border-blue-150', gzh: 'bg-emerald-50 text-emerald-600 border-emerald-150' };
                            const data = channelData[cid];
                            return (
                              <div key={cid} className="bg-white p-2.5 rounded-xl border border-neutral-200/60 space-y-1 text-[11px]">
                                <div className="flex justify-between items-center">
                                  <span className={`text-[9px] px-1.5 py-0.5 rounded-sm font-bold border ${platformColors[cid] || 'bg-neutral-100 text-neutral-600'}`}>
                                    {platformNames[cid] || cid}
                                  </span>
                                  <span className="font-bold text-neutral-700">{data.nickname || '未设置昵称'}</span>
                                </div>
                                <div className="flex justify-between text-[10px] text-neutral-500 font-medium">
                                  <span>粉丝量: <strong className="text-neutral-700">{data.followers || '0'}</strong></span>
                                  <span>平均播放: <strong className="text-neutral-700">{data.views || '0'}</strong></span>
                                </div>
                              </div>
                            );
                          })
                        )}
                      </div>
                    </div>
                    <div className="space-y-1.5 pt-2 border-t border-dashed border-neutral-200">
                      <span className="text-[10px] text-neutral-400 font-bold block">渠道审计结论：</span>
                      <span className="text-[10px] text-teal-700 font-semibold block leading-normal">
                        已成功关联 {selectedChannels.length} 个运营主阵地，识别总私域蓄水池潜力。
                      </span>
                    </div>
                  </div>

                  {/* Part 3: Content Audit */}
                  <div className="bg-neutral-50/50 p-4.5 rounded-2xl border border-neutral-150/40 space-y-3 flex flex-col justify-between">
                    <div className="space-y-3">
                      <div className="flex items-center gap-2 text-xs font-bold text-neutral-700">
                        <Layers size={14} className="text-amber-600" />
                        <span>内容素材样本质量 (Creative Review)</span>
                      </div>
                      <div className="p-3 bg-white rounded-xl border border-neutral-200/60 min-h-[90px] flex items-center">
                        <p className="text-xs text-[#424656] leading-relaxed line-clamp-4">
                          {socialContentText || '未提交内容撰写详情'}
                        </p>
                      </div>
                    </div>
                    <div className="space-y-1.5 pt-2 border-t border-dashed border-neutral-200">
                      <span className="text-[10px] text-neutral-400 font-bold block">历史发布或文案草稿凭证：</span>
                      {contentSamples.length === 0 ? (
                        <span className="text-[10px] text-neutral-400 block italic">（未上传样本，采用标准选题模板）</span>
                      ) : (
                        <div className="space-y-1">
                          {contentSamples.map((sample, idx) => (
                            <div key={idx} className="flex items-center justify-between bg-white px-2.5 py-1.5 rounded-lg border border-neutral-150 text-[10px]">
                              <span className="text-neutral-600 font-semibold truncate max-w-[130px] flex items-center gap-1">
                                <FileText size={10} className="text-amber-600 shrink-0" />
                                {sample.name}
                              </span>
                              <span className="text-neutral-400 shrink-0 font-mono text-[9px]">{sample.size}</span>
                            </div>
                          ))}
                        </div>
                      )}
                    </div>
                  </div>
                </div>

                <div className="bg-emerald-50 text-emerald-800 p-4 rounded-2xl border border-emerald-200 text-xs leading-relaxed flex items-start gap-2.5">
                  <span className="text-base select-none shrink-0">🔬</span>
                  <div>
                    <span className="font-bold text-emerald-950 block mb-0.5">客观评估与策略校正：</span>
                    经由您提交的产品册、渠道存量数据多维交叉比对，系统判定：您的产品【{product}】定位为<strong>高价值高精需求模型</strong>，且具备不错的
                    {selectedChannels.map((c, i) => {
                      const names: Record<string, string> = { xhs: '小红书', dy: '抖音', sph: '视频号', gzh: '公众号' };
                      return (i > 0 ? '、' : '') + names[c];
                    })}
                    基础运营底座。我们已根据您实际的渠道流量表现，<strong>动态微调了首两周任务的曝光预期与导流安全阈值</strong>，让蓝图在实际操作中 100% 可落地，而非纸上谈兵。
                  </div>
                </div>
              </div>

              {/* 30-Day Blueprint */}
              <div className="bg-white rounded-3xl p-6 border border-[#ecedfa] shadow-sm">
                <h3 className="font-bold text-[#1e2229] flex items-center gap-2 mb-6">
                  <LineChart size={18} className="text-[#0050cb]" />
                  专属30天落地策略蓝图 (Strategy Blueprint)
                </h3>
                
                <div className="space-y-6">
                  {report.roadmap.map((item, index) => (
                    <div key={index} className="flex gap-4 relative">
                      {index < report.roadmap.length - 1 && (
                        <div className="absolute left-5 top-10 bottom-0 w-0.5 bg-neutral-100"></div>
                      )}
                      
                      <div className="w-10 h-10 rounded-full bg-blue-50 text-[#0050cb] font-bold flex items-center justify-center shrink-0 border border-blue-100 text-sm">
                        {index + 1}
                      </div>
                      
                      <div className="space-y-2 pb-2">
                        <h4 className="font-bold text-sm text-[#0050cb] tracking-wide">{item.week}</h4>
                        <ul className="space-y-1.5">
                          {item.actions.map((act, idx) => (
                            <li key={idx} className="text-sm text-[#424656] leading-relaxed flex items-start gap-2">
                              <span className="text-emerald-500 font-bold select-none shrink-0 mt-0.5">✓</span>
                              <span>{act}</span>
                            </li>
                          ))}
                        </ul>
                      </div>
                    </div>
                  ))}
                </div>
              </div>

              {/* Action Buttons */}
              <div className="bg-[#eef2ff] border border-blue-100 rounded-3xl p-6 flex flex-col md:flex-row items-center justify-between gap-6">
                <div>
                  <h4 className="font-bold text-[#0050cb] flex items-center gap-1.5 text-base mb-1">
                    <Sparkles size={18} className="text-amber-500 animate-pulse" />
                    诊断完成！今日任务与执行路径已定制完毕
                  </h4>
                  <p className="text-xs text-[#424656] leading-relaxed">
                    此策略蓝图已自动作为推荐方案，载入您的 GrowthPulse 智能工作台。您可以点击右侧按钮，前往“今日任务”版块立即启动增长。
                  </p>
                </div>
                
                <div className="flex gap-3 shrink-0 w-full md:w-auto">
                  <button
                    onClick={() => onNavigate('dashboard')}
                    className="flex-1 md:flex-none bg-[#0050cb] hover:bg-[#003fb3] text-white font-bold text-sm px-6 py-3.5 rounded-full transition-all flex items-center justify-center gap-2 shadow-lg shadow-blue-200"
                  >
                    <Play size={16} fill="white" />
                    <span>启动我的 AI 工作台</span>
                  </button>
                </div>
              </div>
            </motion.div>
          )}

          {/* Form Wizard View */}
          {!isGenerating && !showReport && (
            <motion.div
              key="form"
              initial={{ opacity: 0, y: 15 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0 }}
              className="bg-white rounded-3xl p-6 md:p-8 border border-[#ecedfa] shadow-sm"
            >
              {/* Progress Indicator */}
              <div className="flex items-center justify-between gap-4 mb-8">
                <span className="text-xs font-semibold text-neutral-400 font-mono uppercase tracking-wider">
                  步骤 {step} / 5
                </span>
                <div className="flex-1 max-w-[200px] h-1.5 bg-neutral-100 rounded-full overflow-hidden">
                  <div 
                    className="h-full bg-[#0050cb] rounded-full transition-all duration-300"
                    style={{ width: `${(step / 5) * 100}%` }}
                  ></div>
                </div>
              </div>

              {/* Step 1: Industry */}
              {step === 1 && (
                <div className="space-y-6">
                  <div className="space-y-2">
                    <h2 className="text-xl md:text-2xl font-bold text-[#1e2229]">第一步：选择您的主营行业类型</h2>
                    <p className="text-sm text-[#424656]">我们将基于行业特性匹配符合特定平台算法的诊断规则。</p>
                  </div>

                  <div className="grid grid-cols-1 gap-3.5">
                    {industries.map((item) => (
                      <button
                        key={item.id}
                        onClick={() => setIndustry(item.id)}
                        className={`text-left p-4 rounded-2xl border transition-all flex items-start justify-between gap-3 ${
                          industry === item.id 
                            ? 'border-[#0050cb] bg-blue-50/40 text-[#0050cb]' 
                            : 'border-neutral-200 hover:border-neutral-300 text-[#1e2229] hover:bg-[#fcfcff]'
                        }`}
                      >
                        <div className="space-y-1">
                          <span className="font-bold text-sm md:text-base block">{item.label}</span>
                          <span className={`text-xs block ${industry === item.id ? 'text-blue-700' : 'text-neutral-500'}`}>
                            {item.desc}
                          </span>
                        </div>
                        {industry === item.id && (
                          <CheckCircle className="text-[#0050cb] shrink-0 mt-0.5" size={18} />
                        )}
                      </button>
                    ))}
                  </div>
                </div>
              )}

              {/* Step 2: Product Name */}
              {step === 2 && (
                <div className="space-y-6">
                  <div className="space-y-2">
                    <h2 className="text-xl md:text-2xl font-bold text-[#1e2229]">第二步：您的主营产品/具体服务是什么？</h2>
                    <p className="text-sm text-[#424656]">例如：跨境宠物用品、精品咖啡外卖、零基础理财社群...</p>
                  </div>

                  <div className="space-y-4">
                    <input
                      type="text"
                      value={product}
                      onChange={(e) => setProduct(e.target.value)}
                      placeholder="请输入主营产品、服务名称或项目核心定位..."
                      className="w-full bg-[#f7f8fc] border border-neutral-200 rounded-2xl px-5 py-4 text-sm md:text-base focus:outline-none focus:ring-2 focus:ring-offset-1 focus:ring-[#0050cb] focus:border-[#0050cb] text-[#1e2229] placeholder:text-neutral-400 font-medium transition-all"
                    />

                    <div className="flex flex-wrap gap-2 pt-2">
                      <span className="text-xs text-neutral-400 self-center font-semibold">推荐快捷输入:</span>
                      {['外贸女装', '宠物自动喂食器', '企业数字化咨询', '同城轻食沙拉店'].map((val) => (
                        <button
                          key={val}
                          type="button"
                          onClick={() => setProduct(val)}
                          className="bg-neutral-100 hover:bg-neutral-200 text-neutral-600 text-xs font-semibold px-3 py-1.5 rounded-full transition-all"
                        >
                          + {val}
                        </button>
                      ))}
                    </div>
                  </div>
                </div>
              )}

              {/* Step 3: Current Stage */}
              {step === 3 && (
                <div className="space-y-6">
                  <div className="space-y-2">
                    <h2 className="text-xl md:text-2xl font-bold text-[#1e2229]">第三步：选择产品当前的增长阶段</h2>
                    <p className="text-sm text-[#424656]">我们将以此定位起步难点，针对性推荐每日增长动作难度。</p>
                  </div>

                  <div className="grid grid-cols-1 gap-3.5">
                    {stages.map((item) => (
                      <button
                        key={item.id}
                        onClick={() => setStage(item.id)}
                        className={`text-left p-4 rounded-2xl border transition-all flex items-start justify-between gap-3 ${
                          stage === item.id 
                            ? 'border-[#0050cb] bg-blue-50/40 text-[#0050cb]' 
                            : 'border-neutral-200 hover:border-neutral-300 text-[#1e2229] hover:bg-[#fcfcff]'
                        }`}
                      >
                        <div className="space-y-1">
                          <span className="font-bold text-sm md:text-base block">{item.label}</span>
                          <span className={`text-xs block leading-relaxed ${stage === item.id ? 'text-blue-700' : 'text-neutral-500'}`}>
                            {item.desc}
                          </span>
                        </div>
                        {stage === item.id && (
                          <CheckCircle className="text-[#0050cb] shrink-0 mt-0.5" size={18} />
                        )}
                      </button>
                    ))}
                  </div>
                </div>
              )}

              {/* Step 4: Bottlenecks */}
              {step === 4 && (
                <div className="space-y-6">
                  <div className="space-y-2">
                    <h2 className="text-xl md:text-2xl font-bold text-[#1e2229]">第四步：当前阻碍您增长的最核心痛点是什么？</h2>
                    <p className="text-sm text-[#424656]">（多选，基于1012条同业评论提炼。我们以此为重点为您优化首周任务列表）</p>
                  </div>

                  <div className="grid grid-cols-1 gap-3">
                    {allBottlenecks.map((item) => {
                      const isSelected = bottlenecks.includes(item.id);
                      return (
                        <button
                          key={item.id}
                          onClick={() => toggleBottleneck(item.id)}
                          className={`text-left p-4 rounded-2xl border transition-all flex items-start justify-between gap-3 ${
                            isSelected 
                              ? 'border-[#0050cb] bg-blue-50/40 text-[#0050cb]' 
                              : 'border-neutral-200 hover:border-neutral-300 text-[#1e2229] hover:bg-[#fcfcff]'
                          }`}
                        >
                          <div className="space-y-1">
                            <span className="font-bold text-sm md:text-base block">{item.label}</span>
                            <span className={`text-xs block leading-relaxed ${isSelected ? 'text-blue-700' : 'text-neutral-500'}`}>
                              {item.desc}
                            </span>
                          </div>
                          <div className={`w-5 h-5 rounded-md border flex items-center justify-center shrink-0 mt-0.5 ${
                            isSelected ? 'bg-[#0050cb] border-[#0050cb] text-white' : 'border-neutral-300'
                          }`}>
                            {isSelected && <span className="text-xs font-bold leading-none">✓</span>}
                          </div>
                        </button>
                      );
                    })}
                  </div>
                </div>
              )}

              {/* Step 5: Depth Data & Accounts Verification */}
              {step === 5 && (
                <div className="space-y-8 animate-fadeIn">
                  <div className="space-y-2">
                    <div className="flex items-center gap-1.5 flex-wrap">
                      <span className="bg-emerald-100 text-emerald-800 text-[10px] font-extrabold px-2 py-0.5 rounded-full border border-emerald-200">
                        智能客观度升级
                      </span>
                      <h2 className="text-xl md:text-2xl font-bold text-[#1e2229]">第五步：提交深度产品细节与渠道数据 (客观诊断)</h2>
                    </div>
                    <p className="text-xs text-neutral-500 leading-relaxed">
                      请补充输入您的产品、渠道数据、社交账号及现有内容（或拖拽上传物料凭证），AI 引擎将深度结合具体特征做出客观的增长诊断。
                    </p>
                  </div>

                  {/* Part A: Product Detailed Info & Upload */}
                  <div className="bg-neutral-50/40 p-5 rounded-2xl border border-neutral-150/60 space-y-4">
                    <div className="flex items-center justify-between">
                      <label className="text-xs font-bold text-[#1e2229] flex items-center gap-1.5">
                        <Database size={14} className="text-indigo-600" />
                        产品或服务的详细背景介绍（特色、定价、竞品差异等）
                      </label>
                      <span className="text-[10px] text-neutral-400 font-semibold">支持直接上传物料</span>
                    </div>

                    <textarea
                      rows={3}
                      value={productDetail}
                      onChange={(e) => setProductDetail(e.target.value)}
                      placeholder="请详细描述您的产品定位、主打优势、面向客群、目标价格以及目前的主要竞争对手..."
                      className="w-full bg-white border border-neutral-200 rounded-xl p-3.5 text-xs text-[#1e2229] focus:outline-none focus:ring-1 focus:ring-[#0050cb] leading-relaxed transition-all"
                    />

                    {/* Dragger Dropzone */}
                    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                      {/* Upload box */}
                      <button 
                        type="button"
                        onClick={handleSimulateAddDoc}
                        className="border-2 border-dashed border-neutral-200 hover:border-[#0050cb]/50 hover:bg-[#0050cb]/2 bg-white rounded-xl p-4 flex flex-col items-center justify-center text-center cursor-pointer transition-all group w-full"
                      >
                        <UploadCloud size={24} className="text-neutral-400 group-hover:text-[#0050cb] mb-1.5 transition-colors" />
                        <span className="text-[11px] font-bold text-neutral-700 group-hover:text-[#0050cb] transition-colors">
                          上传产品介绍 / PPT / 面料规格
                        </span>
                        <span className="text-[9px] text-neutral-400 mt-0.5">支持 PDF, PPTX, DOC, JPG (单文件 20M 内)</span>
                      </button>

                      {/* File List */}
                      <div className="bg-white rounded-xl border border-neutral-200/60 p-3 space-y-2">
                        <span className="text-[10px] font-bold text-neutral-500 block">已就绪的产品文档凭证 ({productDocs.length})：</span>
                        {productDocs.length === 0 ? (
                          <div className="text-center py-6 text-[10px] text-neutral-400">暂未上传任何文件，点击左侧模拟选择上传</div>
                        ) : (
                          <div className="space-y-1.5 max-h-[100px] overflow-y-auto">
                            {productDocs.map((doc, idx) => (
                              <div key={idx} className="flex items-center justify-between bg-neutral-50/50 p-2 rounded-lg border border-neutral-150 text-[10px]">
                                <div className="flex items-center gap-1.5 text-neutral-600 font-medium truncate max-w-[130px]">
                                  <FileText size={12} className="text-indigo-600 shrink-0" />
                                  <span className="truncate">{doc.name}</span>
                                </div>
                                <div className="flex items-center gap-2 shrink-0">
                                  <span className="text-neutral-400 font-mono text-[9px]">{doc.size}</span>
                                  <button 
                                    type="button" 
                                    onClick={() => handleRemoveDoc(doc.name)}
                                    className="text-neutral-400 hover:text-red-500 p-0.5 rounded transition-colors"
                                  >
                                    <Trash2 size={12} />
                                  </button>
                                </div>
                              </div>
                            ))}
                          </div>
                        )}
                      </div>
                    </div>
                  </div>

                  {/* Part B: Channel Select & Data Input */}
                  <div className="bg-neutral-50/40 p-5 rounded-2xl border border-neutral-150/60 space-y-4">
                    <label className="text-xs font-bold text-[#1e2229] flex items-center gap-1.5 block">
                      <Globe size={14} className="text-teal-600" />
                      已经在运营的渠道数据与社媒账号 (多选)
                    </label>

                    {/* Platform Selector buttons */}
                    <div className="grid grid-cols-4 gap-2">
                      {[
                        { id: 'xhs', name: '小红书' },
                        { id: 'dy', name: '抖音' },
                        { id: 'sph', name: '微信视频号' },
                        { id: 'gzh', name: '微信公众号' }
                      ].map(ch => {
                        const isActive = selectedChannels.includes(ch.id);
                        return (
                          <button
                            key={ch.id}
                            type="button"
                            onClick={() => toggleChannel(ch.id)}
                            className={`py-2 px-3 rounded-lg border text-xs font-bold text-center transition-all ${
                              isActive 
                                ? 'bg-teal-50 text-teal-700 border-teal-300 shadow-xs' 
                                : 'bg-white text-neutral-500 border-neutral-200 hover:bg-neutral-50'
                            }`}
                          >
                            <span className="flex items-center justify-center gap-1">
                              {isActive && <Check size={11} />}
                              {ch.name}
                            </span>
                          </button>
                        );
                      })}
                    </div>

                    {/* Metrics detail form */}
                    {selectedChannels.length > 0 && (
                      <div className="bg-white rounded-xl border border-neutral-200/60 p-3.5 space-y-3.5">
                        <span className="text-[10px] font-bold text-neutral-400 block uppercase tracking-wider">补充已绑定的渠道账号指标</span>
                        <div className="space-y-3">
                          {selectedChannels.map(cid => {
                            const platformNames: Record<string, string> = { xhs: '小红书', dy: '抖音', sph: '视频号', gzh: '公众号' };
                            return (
                              <div key={cid} className="grid grid-cols-1 md:grid-cols-3 gap-2.5 items-center pb-3 border-b border-neutral-100 last:border-b-0 last:pb-0">
                                <span className="text-xs font-bold text-neutral-700 md:col-span-1 flex items-center gap-1">
                                  <span className="w-1.5 h-1.5 rounded-full bg-teal-500"></span>
                                  {platformNames[cid] || cid}
                                </span>
                                <div className="md:col-span-2 grid grid-cols-3 gap-2">
                                  <input
                                    type="text"
                                    value={channelData[cid].nickname}
                                    onChange={(e) => handleUpdateChannelData(cid, 'nickname', e.target.value)}
                                    placeholder="账号昵称"
                                    className="px-2 py-1.5 bg-neutral-50 focus:bg-white text-[11px] rounded border border-neutral-200 focus:outline-none focus:ring-1 focus:ring-[#0050cb]"
                                  />
                                  <input
                                    type="text"
                                    value={channelData[cid].followers}
                                    onChange={(e) => handleUpdateChannelData(cid, 'followers', e.target.value)}
                                    placeholder="粉丝数量"
                                    className="px-2 py-1.5 bg-neutral-50 focus:bg-white text-[11px] rounded border border-neutral-200 focus:outline-none focus:ring-1 focus:ring-[#0050cb]"
                                  />
                                  <input
                                    type="text"
                                    value={channelData[cid].views}
                                    onChange={(e) => handleUpdateChannelData(cid, 'views', e.target.value)}
                                    placeholder="平均播放"
                                    className="px-2 py-1.5 bg-neutral-50 focus:bg-white text-[11px] rounded border border-neutral-200 focus:outline-none focus:ring-1 focus:ring-[#0050cb]"
                                  />
                                </div>
                              </div>
                            );
                          })}
                        </div>
                      </div>
                    )}
                  </div>

                  {/* Part C: Content Samples & Drafts */}
                  <div className="bg-neutral-50/40 p-5 rounded-2xl border border-neutral-150/60 space-y-4">
                    <div className="flex items-center justify-between">
                      <label className="text-xs font-bold text-[#1e2229] flex items-center gap-1.5">
                        <Layers size={14} className="text-amber-600" />
                        历史发布过的内容选题、文案草稿及引流形式
                      </label>
                      <span className="text-[10px] text-neutral-400 font-semibold">提升转化路径剖析科学性</span>
                    </div>

                    <textarea
                      rows={3}
                      value={socialContentText}
                      onChange={(e) => setSocialContentText(e.target.value)}
                      placeholder="您可以输入目前已发文案样例、选题偏好、私域导流话术，或者粘贴主页/推文链接..."
                      className="w-full bg-white border border-neutral-200 rounded-xl p-3.5 text-xs text-[#1e2229] focus:outline-none focus:ring-1 focus:ring-[#0050cb] leading-relaxed transition-all"
                    />

                    {/* Content Upload Drag-drop */}
                    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                      {/* Upload Box */}
                      <button 
                        type="button"
                        onClick={handleSimulateAddSample}
                        className="border-2 border-dashed border-neutral-200 hover:border-[#0050cb]/50 hover:bg-[#0050cb]/2 bg-white rounded-xl p-4 flex flex-col items-center justify-center text-center cursor-pointer transition-all group w-full"
                      >
                        <UploadCloud size={24} className="text-neutral-400 group-hover:text-[#0050cb] mb-1.5 transition-colors" />
                        <span className="text-[11px] font-bold text-neutral-700 group-hover:text-[#0050cb] transition-colors">
                          上传推文草稿 / 脚本分镜 / 发布截图
                        </span>
                        <span className="text-[9px] text-neutral-400 mt-0.5">支持 MP4, PNG, JPG, EXCEL (单文件 50M 内)</span>
                      </button>

                      {/* Content File List */}
                      <div className="bg-white rounded-xl border border-neutral-200/60 p-3 space-y-2">
                        <span className="text-[10px] font-bold text-neutral-500 block">已备选的内容及素材凭证 ({contentSamples.length})：</span>
                        {contentSamples.length === 0 ? (
                          <div className="text-center py-6 text-[10px] text-neutral-400">暂无内容素材，点击左侧模拟选择上传</div>
                        ) : (
                          <div className="space-y-1.5 max-h-[100px] overflow-y-auto">
                            {contentSamples.map((sample, idx) => (
                              <div key={idx} className="flex items-center justify-between bg-neutral-50/50 p-2 rounded-lg border border-neutral-150 text-[10px]">
                                <div className="flex items-center gap-1.5 text-neutral-600 font-medium truncate max-w-[130px]">
                                  <FileText size={12} className="text-amber-600 shrink-0" />
                                  <span className="truncate">{sample.name}</span>
                                </div>
                                <div className="flex items-center gap-2 shrink-0">
                                  <span className="text-neutral-400 font-mono text-[9px]">{sample.size}</span>
                                  <button 
                                    type="button" 
                                    onClick={() => handleRemoveSample(sample.name)}
                                    className="text-neutral-400 hover:text-red-500 p-0.5 rounded transition-colors"
                                  >
                                    <Trash2 size={12} />
                                  </button>
                                </div>
                              </div>
                            ))}
                          </div>
                        )}
                      </div>
                    </div>
                  </div>
                </div>
              )}

              {/* Navigation Buttons */}
              <div className="mt-8 pt-6 border-t border-neutral-100 flex items-center justify-between gap-4">
                <button
                  type="button"
                  onClick={handlePrev}
                  className="bg-neutral-100 hover:bg-neutral-200 text-[#424656] font-bold text-sm px-6 py-3 rounded-full transition-all flex items-center gap-1"
                >
                  <ArrowLeft size={16} />
                  <span>返回</span>
                </button>

                <button
                  type="button"
                  onClick={handleNext}
                  disabled={
                    (step === 1 && !industry) ||
                    (step === 2 && !product.trim()) ||
                    (step === 3 && !stage) ||
                    (step === 4 && bottlenecks.length === 0) ||
                    (step === 5 && (!productDetail.trim() || selectedChannels.length === 0))
                  }
                  className="bg-[#0050cb] hover:bg-[#003fb3] text-white disabled:bg-neutral-200 disabled:text-neutral-400 disabled:cursor-not-allowed font-bold text-sm px-6 py-3 rounded-full transition-all flex items-center gap-1.5"
                >
                  <span>{step === 5 ? '提交生成客观诊断报告' : '继续下一步'}</span>
                  <ArrowRight size={16} />
                </button>
              </div>
            </motion.div>
          )}
        </AnimatePresence>
      </main>
    </div>
  );
}
```

