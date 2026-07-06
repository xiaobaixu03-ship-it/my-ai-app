# PlaybookMarket\.tsx

```TypeScript
import { useState } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  Home,
  Search, 
  Bell, 
  Sparkles, 
  Clock, 
  Zap, 
  CheckCircle, 
  HelpCircle, 
  SlidersHorizontal,
  ChevronRight,
  BookOpen,
  Eye,
  Check,
  X,
  Copy,
  Award,
  Terminal
} from 'lucide-react';
import { PageId, Playbook } from '../types';

interface PlaybookMarketProps {
  onNavigate: (page: PageId) => void;
  onGoBack: () => void;
  onGoHome: () => void;
}

interface MarketingSkillDetail {
  name: string;
  category: 'Acquisition' | 'Conversion' | 'Retention' | 'Brand/Product' | 'Analytics';
  description: string;
  recommendedTools: string[];
  kpi: string;
}

interface PlaybookDetail {
  id: string;
  overview: string;
  skills: MarketingSkillDetail[];
  sandbox: {
    title: string;
    description: string;
    inputLabel: string;
    placeholder: string;
    defaultValue: string;
    generateFn: (input: string) => string[];
  };
}

export default function PlaybookMarket({ onNavigate, onGoBack, onGoHome }: PlaybookMarketProps) {
  const [selectedCategory, setSelectedCategory] = useState('全部');
  const [selectedPlaybook, setSelectedPlaybook] = useState<Playbook | null>(null);
  const [showSuccessToast, setShowSuccessToast] = useState(false);
  const [replanTasks, setReplanTasks] = useState(true);

  // High-fidelity Preview Drawer States
  const [previewingPlaybookId, setPreviewingPlaybookId] = useState<string | null>(null);
  const [activePreviewTab, setActivePreviewTab] = useState<'skills' | 'sandbox'>('skills');
  const [sandboxInput, setSandboxInput] = useState('');
  const [isGeneratingSandbox, setIsGeneratingSandbox] = useState(false);
  const [sandboxResult, setSandboxResult] = useState<string[] | null>(null);
  const [copiedIndex, setCopiedIndex] = useState<number | null>(null);

  const playbooks: Playbook[] = [
    { 
      id: 'pb-1', 
      title: '全球 LinkedIn 获客攻势', 
      skillsCount: 3, 
      duration: '30 天', 
      dailyTime: '30 分钟', 
      tags: ['获客增长', 'B2B 外贸'], 
      icon: '🔗',
      category: '外贸'
    },
    { 
      id: 'pb-2', 
      title: '多渠道内容自动化矩阵', 
      skillsCount: 3, 
      duration: '45 天', 
      dailyTime: '20 分钟', 
      tags: ['品牌战略', '内容营销'], 
      icon: '📱',
      category: '电商'
    },
    { 
      id: 'pb-3', 
      title: 'SEO 枢纽：海外站排名重塑', 
      skillsCount: 3, 
      duration: '90 天', 
      dailyTime: '15 分钟', 
      tags: ['流量入口', 'SEO'], 
      icon: '🕸️',
      category: '外贸'
    },
    { 
      id: 'pb-4', 
      title: '冷启动邮件自动化序列', 
      skillsCount: 2, 
      duration: '14 天', 
      dailyTime: '20 分钟', 
      tags: ['获客增长', '高转化'], 
      icon: '✉️',
      category: 'SaaS'
    },
    { 
      id: 'pb-5', 
      title: '红人营销：从筛选到转化', 
      skillsCount: 2, 
      duration: '60 天', 
      dailyTime: '40 分钟', 
      tags: ['社交媒体', '品牌背书'], 
      icon: '🛍️',
      category: '本地生活'
    },
    { 
      id: 'pb-6', 
      title: '精细化数据追踪与反哺', 
      skillsCount: 2, 
      duration: '21 天', 
      dailyTime: '15 分钟', 
      tags: ['技术增长', '决策辅助'], 
      icon: '📊',
      category: 'SaaS'
    },
  ];

  // High-fidelity marketing skills metadata database inspired by Corey Haines' marketingskills structure
  const playbookDetailsData: Record<string, PlaybookDetail> = {
    'pb-1': {
      id: 'pb-1',
      overview: '通过 LinkedIn Sales Navigator 开展高精度客户图谱绘制，配合痛点穿透式的个性化私信开发序列，全方位打通海外 B2B 采购决策链条。',
      skills: [
        { name: 'ICP 理想客群画像定位与检索 (Acquisition)', category: 'Acquisition', description: '定义高纯度的 B2B 理想买家画像，针对目标国家、行业规模、岗位级别编写 Sales Navigator 的 Boolean 逻辑检索语句，精准定位采购决策者。', recommendedTools: ['Sales Navigator', 'Apollo.io'], kpi: '目标决策链人群检索纯度提升至 95%' },
        { name: '冷启动人际链接破冰话术 (Cold Connection)', category: 'Acquisition', description: '摒弃任何生硬推销！打磨极简、真诚的领英邀请加好友话术，通过共同兴趣、行业求助或专业共鸣切入，建立深度信任起点。', recommendedTools: ['Notion', 'GrowthPulse AI'], kpi: '邀请加回通过率突破 35%' },
        { name: 'B2B 社交媒体专业声量建设 (Social Selling)', category: 'Brand/Product', description: '在领英日常持续分发行业趋势深度见解或产品工艺拆解，将个人主页塑造为极高转化率的 B2B 落地页，激发采购主动私信询盘。', recommendedTools: ['Shield App', 'Canva'], kpi: '主页点击至询盘转化率提升 5.4%' }
      ],
      sandbox: {
        title: 'B2B 领英高通过率邀请函生成器',
        description: '输入您的行业产品与目标客户身份，AI 将即时为您打磨 3 套不带任何销售推销套路、高接纳度的个性化破冰邀请函。',
        inputLabel: '您的核心产品及目标买家职位',
        placeholder: '例如: 环保包装袋生产工厂，目标买家是 欧美服装品牌供应链采购总监',
        defaultValue: '高防皱重磅真丝衬衫生产商，目标买家是 欧美轻奢女装品牌供应链总监',
        generateFn: (input: string) => {
          const clean = input.trim() || '高防皱重磅真丝衬衫生产商，目标买家是 欧美轻奢女装品牌供应链总监';
          return [
            `Hi [First Name], noticed you're scaling premium apparel collections. I've been researching the delicate balance between luxury silks and travel-ready wrinkle resistance. Love to connect and exchange some fabric insights with you! - [Your Name]`,
            `Hi [First Name], absolute fan of your brand's minimalist aesthetic. As an artisan specializing in modern tech-treated silk fabrics, I closely follow leaders in this niche. Would love to stay connected here to share developments. - [Your Name]`,
            `Hello [First Name], I see we both share a passion for high-end sustainable materials. We recently solved the micro-wrinkle challenge in heavy silk shirts for active professionals. Happy to connect as industry peers! - [Your Name]`
          ];
        }
      }
    },
    'pb-2': {
      id: 'pb-2',
      overview: '深挖品牌核心资产，精细化打造符合各大社媒（小红书/抖音等）去中心化算法机制的爆款内容图文与口播短视频，形成选题、文案及全渠道自动分发的闭环增长底座。',
      skills: [
        { name: '直击痛点式爆款标题撰写 (Direct-Response)', category: 'Conversion', description: '利用受众的核心焦虑、强烈痛点或反直觉信息，撰写极具点击欲的小红书爆款封面字与首句 Hook，锁定用户黄金前 3 秒注意力。', recommendedTools: ['小红书', 'GrowthPulse AI'], kpi: '单条推文平均点击率（CTR）提升 40%' },
        { name: '高完播率 15s 口播视频分镜脚本设计', category: 'Conversion', description: '拆解高留存口播脚本公式（黄金 3 秒痛点 Hook -> 痛点升级 -> 给出核心解决方案 -> 引导互动的行动号召 CTA），让完播率最大化。', recommendedTools: ['剪映', '飞书文档'], kpi: '5秒视频完播率平均提升 18%' },
        { name: '全渠道数据追踪与推荐算法共振', category: 'Acquisition', description: '深入理解主流短视频和图文平台的去中心化流量分配机制，设计安全无痕的私域导流闭环，最大化长尾自然流量推荐。', recommendedTools: ['新榜', '零克查词'], kpi: '单篇内容自然推荐曝光量提升 1.5 倍' }
      ],
      sandbox: {
        title: '小红书爆款 Hook 与标题文案生成器',
        description: '输入您的产品特征与痛点，AI 将融合消费者行为心理学，自动生成 3 种极易引起高评论、高点赞咨询的红书爆款标题。',
        inputLabel: '您的产品特征或痛点',
        placeholder: '例如: 免烫重磅真丝衬衫，好清洗不缩水',
        defaultValue: '免烫重磅真丝衬衫，主打防折皱不用熨烫，好清洗不缩水',
        generateFn: (input: string) => {
          const clean = input.trim() || '免烫重磅真丝衬衫，主打防折皱不用熨烫，好清洗不缩水';
          return [
            `🔥 救命！真丝衬衫终于不用手熨了？打工人通勤有救了！(附懒人清洗教程)`,
            `反直觉！为什么穿了这么多年真丝，你依然觉得它“娇气又难伺候”？其实是选错了面料！`,
            `老钱风的尽头是干练！这件免熨重磅真丝，穿去连续开会5小时没留下一道褶子，同事全在找我要链接...`
          ];
        }
      }
    },
    'pb-3': {
      id: 'pb-3',
      overview: '针对独立站进行全方位的白帽 SEO 重整。从高意图关键词规划、单页 TDK 语义重组，到构建权威的“主题集群 (Topic Clusters)”，牢牢夺取搜索自然流量王座。',
      skills: [
        { name: '商业意图驱动型关键词深度研究', category: 'Acquisition', description: '筛选具备高转化购买倾向、意图明确的成长性长尾关键词。避开高竞争的泛词，挖掘蓝海搜索流量。', recommendedTools: ['SEMrush', 'Ahrefs'], kpi: '目标搜索词首屏占位率提升 50%' },
        { name: '单页架构高权重 TDK Copywriting', category: 'Conversion', description: '严格遵循 Google 最新语义推荐规范，编写融合核心主副关键词、长尾词的 Meta Title、Meta Description 以及 H1/H2 层级，提升点击率。', recommendedTools: ['Google Search Console'], kpi: '网页搜索点击转化率（CTR）提升 8%' },
        { name: '语义化内容枢纽集群规划 (Topic Cluster)', category: 'Brand/Product', description: '构建高权威的“支柱页面 (Pillar Page)”和“子主题群”，通过标准内链交叉网网结，确立搜索引擎对站点在垂直领域的专家（E-E-A-T）信任。', recommendedTools: ['Screaming Frog'], kpi: '整站核心域名权重 (Domain Authority) 快速上涨' }
      ],
      sandbox: {
        title: 'Google SEO TDK 智能规划器',
        description: '输入您的英文核心产品或主推服务，AI 将自动输出符合 Google 最佳实践的 Meta Title、Description 以及建议长尾关键词。',
        inputLabel: '您的英文产品或服务主打卖点',
        placeholder: '例如: custom heavy silk blouses, wrinkle-free, manufacturer wholesale price',
        defaultValue: 'anti-wrinkle heavy silk blouses wholesale manufacturer with low MOQ',
        generateFn: (input: string) => {
          const clean = input.trim() || 'anti-wrinkle heavy silk blouses wholesale manufacturer with low MOQ';
          return [
            `[Meta Title] Wholesale Anti-Wrinkle Heavy Silk Blouses Manufacturer | Premium Mulberry Silk`,
            `[Meta Description] Looking for a low-MOQ, wrinkle-free heavy silk blouse partner? We are a certified manufacturer supplying premium, travel-ready 100% mulberry silk shirts at factory prices. Get a free swatch catalog today!`,
            `[Optimized Keywords] anti-wrinkle silk blouse wholesale, custom heavy silk shirts, luxury silk apparel manufacturer, low MOQ silk blouses`
          ];
        }
      }
    },
    'pb-4': {
      id: 'pb-4',
      overview: '打磨极其简炼、直击决策人核心痛点并符合国际反垃圾法案的高到达率冷启动开发信（Cold Outbound Email）。配合多轮动态跟进序列，促成大量优质意向反馈。',
      skills: [
        { name: '高转化率 Cold Outreach 文案打磨', category: 'Acquisition', description: '严格遵循“低于 120 字、单刀直入、真诚客观、结尾强单一 CTA”的现代开发信规范，快速争取建联。', recommendedTools: ['Instantly.ai', 'Lemlist'], kpi: '开发信平均回复率突破 12%' },
        { name: '多轮触发跟进序列与节奏设计 (Drip Sequence)', category: 'Retention', description: '规划 4-5 轮具有差异化切入点、价值递进且不造成骚扰的自动化跟进邮件，并在正确的时间进行多链路多渠道互动。', recommendedTools: ['HubSpot', 'Salesforce'], kpi: '跟进邮件对总意向贡献率增加 60%' }
      ],
      sandbox: {
        title: '痛点聚焦型冷启动开发信智能撰写',
        description: '输入您的受众痛点与核心价值，AI 将在数秒内为您产出一封兼顾精简与商业说服力的英文外发冷开发邮件模板。',
        inputLabel: '客户主要痛点与您的核心价值',
        placeholder: '例如: 传统真丝衬衫极易起皱，我们提供最新微免烫工艺真丝女装，出厂价直销',
        defaultValue: 'Traditional silk blouses wrinkle too easily; our patented micro-iron silk fabric keeps apparel pristine all day, custom wholesale at direct-factory price.',
        generateFn: (input: string) => {
          const clean = input.trim() || 'Traditional silk blouses wrinkle too easily; our patented micro-iron silk fabric keeps apparel pristine all day, custom wholesale at direct-factory price.';
          return [
            `Subject: wrinkle issue with silk inventory? / Quick question`,
            `Hi [First Name],\n\nQuick question: Are you seeing high return rates on your silk blouses due to wrinkling during shipping or daily wear?\n\nWe recently helped a leading lifestyle label reduce fabric returns by 40% using our patented micro-iron 100% mulberry silk—offering the luxury look without the high-maintenance wrinkles.\n\nSince we manufacture in-house, we can supply this at factory direct pricing with custom branding and low MOQs.\n\nWould you be open to a brief 5-minute call next Tuesday to see if we'd be a fit to send over some sample swatches?\n\nBest,\n\n[Your Name]`,
            `Subject: fabric innovation: wrinkle-free mulberry silk shirts`
          ];
        }
      }
    },
    'pb-5': {
      id: 'pb-5',
      overview: '建立标准化的海外/国内 KOC/KOL 精准筛选评估模型。打磨高回复率的网红合作邀约 Pitch 文案，利用数据跟进红人带货表现，达成品效双赢。',
      skills: [
        { name: 'KOL 账号质量与合理报价模型审计', category: 'Acquisition', description: '排查水分粉丝，审核平均互动率与粉丝画像匹配度，精准评估带货潜力与合理价格。', recommendedTools: ['NoxInfluencer', 'Modash'], kpi: '红人合作资金ROI提升 30%' },
        { name: '高回复率红人合作 Pitch 话术设计', category: 'Acquisition', description: '撰写具有高吸引力、表意清晰的合作 Pitch 邮件，提供双赢的返利机制与素材支持。', recommendedTools: ['Gmail', 'GrowthPulse AI'], kpi: '红人建联合作达成率提高 20%' }
      ],
      sandbox: {
        title: '高回复率红人合作 Pitch 话术生成器',
        description: '输入您的分成方案/赠品信息，AI 将为您生成一套大方得体、红人极其乐意接单的英文/中文双语合作邀约草稿。',
        inputLabel: '您的推广合作优势 (如免费样品/返利提成)',
        placeholder: '例如: 赠送399元防起皱重磅真丝衬衫1件，销售额返佣 15%',
        defaultValue: '赠送价值599元微免烫重磅真丝衬衫 1 件 + 销售订单实付金额返佣 15%',
        generateFn: (input: string) => {
          const clean = input.trim() || '赠送价值599元微免烫重磅真丝衬衫 1 件 + 销售订单实付金额返佣 15%';
          return [
            `Hi [Creator Name],\n\nAbsolutely love your styling videos, especially how you blend elegance with daily comfort! Your recent office lookbook was so inspiring.\n\nI’m reaching out from [Your Brand]. We’ve developed a patented micro-iron 100% heavy mulberry silk shirt that busy professionals can wear straight out of their luggage.\n\nWe’d love to send you one of our best-selling silk blouses (valued at ￥599) as a completely free gift—no strings attached. Just want to hear your honest feedback!\n\nIf your audience loves it, we also offer a generous 15% affiliate commission for any sales generated by your custom discount code.\n\nLet me know if we can ship a piece to your preferred address. Which size do you usually wear?\n\nWarmly,\n\n[Your Name]`,
            `您好 [红人名称]！关注您的小红书穿搭日记很久了，您在老钱风、极简轻熟通勤穿搭上的美学感悟与我们的品牌调性高度重合...我们想给您免费寄送一件价值599元的最新防起皱重磅真丝衬衫（无需返图），如果您和粉丝喜欢，还可提供15%专属返利提成...`
          ];
        }
      }
    },
    'pb-6': {
      id: 'pb-6',
      overview: '建立以增长实验（Growth Sprint）为核心的数据反馈机制。重构全域营销漏斗，通过同期群留存、像素归因与转化漏洞剖析，实现数据驱动的快速决策。',
      skills: [
        { name: 'Funnel Leak Analytics', category: 'Analytics', description: '精准排查流量在落地页、加购、结账等各个节点流失的根源，量化提升空间。', recommendedTools: ['Hotjar', 'Google Analytics 4'], kpi: '核心漏斗整体流失率减少 15%' },
        { name: 'Micro-Conversion A/B Testing', category: 'Conversion', description: '针对按钮文案、定价排版、主视觉进行小流量 A/B 测试，数据显著后全量上线。', recommendedTools: ['VWO', 'Optimizely'], kpi: '单次改版促成 8% - 12% 转化率提升' }
      ],
      sandbox: {
        title: '增长实验北极星指标与漏斗诊断器',
        description: '输入您当前的流量与转化数值，AI 引擎将深度剖析瓶颈，并输出一套科学的漏斗优化诊断建议与预估 ROI。',
        inputLabel: '月均访问量 & 当前平均转化率',
        placeholder: '例如: 月流量 10,000，平均加购率 3%，最终支付率 0.8%',
        defaultValue: '月访问 15,000，加购率 2.5%，最终询盘/支付转化率 0.5%',
        generateFn: (input: string) => {
          const clean = input.trim() || '月访问 15,000，加购率 2.5%，最终询盘/支付转化率 0.5%';
          return [
            `【转化漏斗瓶颈诊断报告】\n\n1. 诊断现状：您输入的月访问量为 15,000，加购率为 2.5%（行业基准为 3.5%-4%），最终转化率为 0.5%（行业优质基准为 1.5%-2%）。\n\n2. 漏点定位与分析：\n   • 首屏流失率偏高：表明页面价值主张（Value Proposition）不清晰，或加载过慢。建议排查 Web Vitals，并将核心痛点解决文案移到第一屏。\n   • 结算流失高：加购至实际成交流失超过 80%，表明结账阻力过大，通常是因为运费到最后才计算、缺乏快捷支付通道或没有足够的信赖度保障背书（如30天无理由退换标签）。\n\n3. 优化动作（可作为本周增长实验 A/B Test 目标）：\n   • 动作 A: 对商品页增加“防起皱不烫，洗后不皱”的动态效果演示与免烫徽标（预估提升加购率至 3.2%）。\n   • 动作 B: 启动“加购未付款召回 Drip 短信/邮件序列”（预估挽回 15% 意向订单）。\n\n4. 预期增长 ROI：整体转化率提升至 1.2% 时，在流量不增加的前提下，每月询盘/订单将从 75 个攀升至 180 个，业绩直接暴涨 140%！`
          ];
        }
      }
    }
  };

  const filteredPlaybooks = selectedCategory === '全部' 
    ? playbooks 
    : playbooks.filter(p => p.category === selectedCategory);

  const handleEnablePlaybook = () => {
    setSelectedPlaybook(null);
    setShowSuccessToast(true);
    setTimeout(() => {
      setShowSuccessToast(false);
    }, 4000);
  };

  const handleOpenPreview = (pbId: string) => {
    setPreviewingPlaybookId(pbId);
    setActivePreviewTab('skills');
    setSandboxResult(null);
    setCopiedIndex(null);
    // Initialize sandbox input with default value
    const detail = playbookDetailsData[pbId];
    if (detail) {
      setSandboxInput(detail.sandbox.defaultValue);
    } else {
      setSandboxInput('');
    }
  };

  const handleRunSandbox = (pbId: string) => {
    const detail = playbookDetailsData[pbId];
    if (!detail) return;
    setIsGeneratingSandbox(true);
    setSandboxResult(null);

    setTimeout(() => {
      const results = detail.sandbox.generateFn(sandboxInput);
      setSandboxResult(results);
      setIsGeneratingSandbox(false);
    }, 1500);
  };

  const handleCopyText = (text: string, index: number) => {
    navigator.clipboard.writeText(text);
    setCopiedIndex(index);
    setTimeout(() => {
      setCopiedIndex(null);
    }, 2000);
  };

  return (
    <div id="playbook-root" className="bg-[#f3f5fa] min-h-screen text-[#191b24] font-sans pb-20 relative selection:bg-[#0050cb]/20">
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
            <span className="font-bold text-lg text-[#0050cb]">GrowthPulse 营销智库</span>
          </div>

          <div className="flex items-center gap-6">
            <div className="relative hidden md:block w-72">
              <span className="absolute inset-y-0 left-3 flex items-center text-neutral-400">
                <Search size={16} />
              </span>
              <input 
                type="text" 
                placeholder="搜索智库、操作指南..." 
                className="w-full bg-neutral-100 focus:bg-white text-xs py-2 pl-9 pr-4 rounded-xl border border-transparent focus:border-[#0050cb]/50 outline-none transition-all"
              />
            </div>
            
            <nav className="flex items-center gap-2">
              <button 
                onClick={() => onNavigate('dashboard')}
                className="px-4 py-2 text-[#424656] hover:text-[#0050cb] font-medium text-sm rounded-xl hover:bg-neutral-50 transition-colors"
              >
                工作台
              </button>
              <button 
                className="px-4 py-2 bg-[#ecedfa] text-[#0050cb] font-semibold text-sm rounded-xl"
              >
                我的智库
              </button>
            </nav>

            <div className="flex items-center gap-3">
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
        {/* Intro Header */}
        <div className="bg-gradient-to-r from-[#0050cb] to-[#003fa4] text-white p-8 md:p-10 rounded-3xl shadow-md flex flex-col md:flex-row justify-between items-start md:items-center gap-6 mb-8 relative overflow-hidden group">
          {/* Decorative elements */}
          <div className="absolute right-0 bottom-0 w-64 h-64 bg-white/5 rounded-full blur-3xl pointer-events-none group-hover:scale-110 transition-transform duration-700"></div>
          
          <div className="space-y-3 max-w-2xl">
            <span className="px-3 py-1 bg-white/10 text-white font-bold text-xs rounded-full uppercase tracking-wider">
              Playbook Best Practices Guide
            </span>
            <h1 className="text-2xl md:text-3xl font-extrabold tracking-tight">Playbook 最佳操作指南</h1>
            <p className="text-white/80 text-sm leading-relaxed">
              由 AI 专家和全球行业领袖共同深度打磨的高效营销增长方案，即插即用。全闭环覆盖，赋能您的全链路营销。
            </p>
          </div>

          <button className="px-6 py-3 bg-white text-[#0050cb] font-bold text-sm rounded-xl hover:bg-neutral-50 shadow-md transition-all active:scale-95 shrink-0">
            快速配置
          </button>
        </div>

        {/* Filter Bar */}
        <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8">
          {/* Category tabs */}
          <div className="flex items-center gap-2 overflow-x-auto pb-1">
            {['全部', '外贸', '本地生活', '电商', 'SaaS'].map((cat) => (
              <button
                key={cat}
                onClick={() => setSelectedCategory(cat)}
                className={`px-5 py-2.5 rounded-full text-xs font-bold transition-all shrink-0 ${
                  selectedCategory === cat 
                    ? 'bg-[#0050cb] text-white shadow-md' 
                    : 'bg-white text-[#424656] hover:bg-neutral-50 hover:text-[#0050cb]'
                }`}
              >
                {cat}
              </button>
            ))}
          </div>

          {/* Quick sort tags */}
          <div className="flex items-center gap-4 text-xs font-semibold text-[#424656] self-end sm:self-auto">
            <span className="text-[#0050cb] border-b-2 border-[#0050cb] pb-0.5 cursor-pointer">最热</span>
            <span className="hover:text-[#0050cb] transition-colors cursor-pointer">最新</span>
            <span className="hover:text-[#0050cb] transition-colors cursor-pointer">适合你</span>
            <SlidersHorizontal size={14} className="text-neutral-400 cursor-pointer ml-1" />
          </div>
        </div>

        {/* Playbook Cards Grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {filteredPlaybooks.map((pb) => (
            <div 
              key={pb.id}
              className="bg-white p-7 rounded-3xl border border-[#c2c6d8]/30 shadow-xs hover:shadow-md hover:border-[#0050cb]/30 hover:scale-[1.01] transition-all duration-300 flex flex-col justify-between"
            >
              <div>
                <div className="flex justify-between items-start mb-5">
                  <span className="text-4xl bg-neutral-50 w-14 h-14 rounded-2xl flex items-center justify-center border border-neutral-100 shadow-inner">
                    {pb.icon}
                  </span>
                  <span className="px-2.5 py-1 bg-[#ecedfa] text-[#0050cb] text-[10px] font-bold rounded-lg border border-[#0050cb]/5">
                    {pb.category}
                  </span>
                </div>

                <h3 className="text-lg font-bold text-[#191b24] mb-3 group-hover:text-[#0050cb] transition-colors">
                  {pb.title}
                </h3>

                <div className="flex items-center gap-4 text-xs text-[#424656] mb-5">
                  <span className="flex items-center gap-1">
                    <BookOpen size={13} className="text-neutral-400" />
                    <strong>{pb.skillsCount}</strong> 技能
                  </span>
                  <span className="text-neutral-300">|</span>
                  <span className="flex items-center gap-1">
                    <Clock size={13} className="text-neutral-400" />
                    <strong>{pb.duration}</strong> / 每日 <strong>{pb.dailyTime}</strong>
                  </span>
                </div>

                {/* Tags */}
                <div className="flex flex-wrap gap-2 mb-6">
                  {pb.tags.map((tag, idx) => (
                    <span 
                      key={idx} 
                      className="px-2 py-0.5 bg-neutral-50 text-neutral-500 text-[10px] font-semibold rounded-sm border border-neutral-100"
                    >
                      {tag}
                    </span>
                  ))}
                </div>
              </div>

              <div className="grid grid-cols-2 gap-3 pt-4 border-t border-neutral-100">
                <button 
                  onClick={() => handleOpenPreview(pb.id)}
                  className="py-2.5 text-[#424656] hover:text-[#0050cb] hover:bg-neutral-50 font-bold text-xs rounded-xl transition-all flex items-center justify-center gap-1 border border-neutral-150"
                >
                  <Eye size={13} />
                  预览
                </button>
                <button 
                  onClick={() => setSelectedPlaybook(pb)}
                  className="py-2.5 bg-[#0050cb] text-white font-bold text-xs rounded-xl hover:bg-[#003fa4] transition-all shadow-sm flex items-center justify-center gap-1 active:scale-95"
                >
                  <Zap size={13} className="fill-white" />
                  启用方案
                </button>
              </div>
            </div>
          ))}
        </div>
      </main>

      {/* Confirmation Modal */}
      <AnimatePresence>
        {selectedPlaybook && (
          <div className="fixed inset-0 z-50 flex items-center justify-center p-4">
            {/* Backdrop */}
            <motion.div 
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onClick={() => setSelectedPlaybook(null)}
              className="absolute inset-0 bg-black/60 backdrop-blur-xs"
            ></motion.div>

            {/* Modal Box */}
            <motion.div 
              initial={{ scale: 0.95, opacity: 0, y: 10 }}
              animate={{ scale: 1, opacity: 1, y: 0 }}
              exit={{ scale: 0.95, opacity: 0, y: 10 }}
              transition={{ type: 'spring', duration: 0.4 }}
              className="bg-white rounded-3xl p-8 max-w-md w-full relative z-10 shadow-2xl border border-neutral-200"
            >
              <button 
                onClick={() => setSelectedPlaybook(null)}
                className="absolute top-4 right-4 p-1 text-neutral-400 hover:text-neutral-600 rounded-lg transition-colors"
              >
                <X size={18} />
              </button>

              <div className="flex items-center gap-3.5 mb-6">
                <div className="w-12 h-12 bg-[#ecedfa] text-[#0050cb] rounded-2xl flex items-center justify-center text-2xl shadow-inner">
                  {selectedPlaybook.icon}
                </div>
                <div>
                  <h3 className="text-lg font-bold text-[#191b24]">{selectedPlaybook.title}</h3>
                  <p className="text-xs text-[#424656]">确认启用此 Playbook？</p>
                </div>
              </div>

              <div className="bg-neutral-50 p-4.5 rounded-2xl mb-6 space-y-3.5 border border-neutral-150">
                <p className="text-xs text-[#424656] leading-relaxed">
                  启用后，系统将自动将该方案包含的 <strong>{selectedPlaybook.skillsCount} 个 AI 技能</strong> 挂载至您的工作区，并将 <strong>{selectedPlaybook.duration}</strong> 的增长日程规划注入您的任务流。
                </p>
                
                <label className="flex items-start gap-2.5 cursor-pointer group pt-2 border-t border-neutral-200/60">
                  <input 
                    type="checkbox" 
                    checked={replanTasks}
                    onChange={(e) => setReplanTasks(e.target.checked)}
                    className="mt-0.5 rounded text-[#0050cb] focus:ring-[#0050cb]/35"
                  />
                  <span className="text-xs text-[#191b24] font-medium group-hover:text-[#0050cb] transition-colors">
                    让 AI 总监基于此方案重新规划本周任务
                  </span>
                </label>
              </div>

              <div className="grid grid-cols-2 gap-3">
                <button 
                  onClick={() => setSelectedPlaybook(null)}
                  className="py-3 bg-neutral-100 hover:bg-neutral-200 text-[#424656] font-bold text-xs rounded-xl transition-all"
                >
                  取消
                </button>
                <button 
                  onClick={handleEnablePlaybook}
                  className="py-3 bg-[#0050cb] text-white font-bold text-xs rounded-xl hover:bg-[#003fa4] transition-all shadow-md active:scale-95"
                >
                  立即启用
                </button>
              </div>
            </motion.div>
          </div>
        )}
      </AnimatePresence>

      {/* High-fidelity Playbook Preview Drawer */}
      <AnimatePresence>
        {previewingPlaybookId && (() => {
          const pb = playbooks.find(p => p.id === previewingPlaybookId);
          const detail = playbookDetailsData[previewingPlaybookId];
          if (!pb || !detail) return null;
          
          return (
            <div className="fixed inset-0 z-50 overflow-hidden flex justify-end">
              {/* Backdrop */}
              <motion.div 
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                exit={{ opacity: 0 }}
                onClick={() => setPreviewingPlaybookId(null)}
                className="absolute inset-0 bg-neutral-900/60 backdrop-blur-xs transition-opacity"
              />

              {/* Slide-over Container */}
              <motion.div 
                initial={{ x: '100%' }}
                animate={{ x: 0 }}
                exit={{ x: '100%' }}
                transition={{ type: 'spring', damping: 26, stiffness: 220 }}
                className="relative w-screen max-w-2xl bg-white shadow-2xl flex flex-col h-full overflow-hidden z-10"
              >
                {/* Drawer Header */}
                <div className="bg-neutral-50 px-6 py-5 border-b border-neutral-200 flex items-center justify-between">
                  <div className="flex items-center gap-3">
                    <span className="text-3xl p-2 bg-white rounded-2xl border border-neutral-200 shadow-xs">
                      {pb.icon}
                    </span>
                    <div>
                      <div className="flex items-center gap-2">
                        <h2 className="text-base md:text-lg font-bold text-[#191b24]">{pb.title}</h2>
                        <span className="px-2 py-0.5 bg-indigo-50 text-indigo-700 text-[10px] font-bold rounded-full border border-indigo-200">
                          {pb.category}
                        </span>
                      </div>
                      <p className="text-xs text-neutral-500 mt-0.5">配置周期：{pb.duration} • 每日建议学时：{pb.dailyTime}</p>
                    </div>
                  </div>
                  <button 
                    onClick={() => setPreviewingPlaybookId(null)}
                    className="p-1.5 hover:bg-neutral-200 text-neutral-400 hover:text-neutral-700 rounded-xl transition-colors"
                  >
                    <X size={20} />
                  </button>
                </div>

                {/* Drawer Body (Scrollable) */}
                <div className="flex-1 overflow-y-auto p-6 space-y-6">
                  {/* General Overview */}
                  <div className="bg-indigo-50/40 p-4.5 rounded-2xl border border-indigo-100/50 space-y-2">
                    <h4 className="text-xs font-bold text-indigo-950 flex items-center gap-1.5">
                      <Sparkles size={14} className="text-indigo-600 animate-pulse" />
                      AI 智能增长蓝图总览 (Playbook Architecture)
                    </h4>
                    <p className="text-xs text-neutral-600 leading-relaxed">
                      {detail.overview}
                    </p>
                  </div>

                  {/* Navigation Tabs inside Preview */}
                  <div className="flex border-b border-neutral-150 p-1 bg-neutral-100 rounded-xl">
                    <button
                      onClick={() => setActivePreviewTab('skills')}
                      className={`flex-1 py-2.5 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1.5 ${
                        activePreviewTab === 'skills'
                          ? 'bg-white text-[#0050cb] shadow-sm'
                          : 'text-neutral-500 hover:text-neutral-800'
                      }`}
                    >
                      <Award size={14} />
                      技能矩阵（{detail.skills.length} 项核心营销能力）
                    </button>
                    <button
                      onClick={() => setActivePreviewTab('sandbox')}
                      className={`flex-1 py-2.5 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1.5 ${
                        activePreviewTab === 'sandbox'
                          ? 'bg-white text-emerald-700 shadow-sm'
                          : 'text-neutral-500 hover:text-neutral-800'
                      }`}
                    >
                      <Terminal size={14} />
                      AI 技能实战沙盒（高保真试用）
                    </button>
                  </div>

                  {/* Tab 1: Skills breakdown */}
                  {activePreviewTab === 'skills' && (
                    <div className="space-y-4">
                      {detail.skills.map((skill, sIdx) => {
                        const catColors: Record<string, string> = {
                          Acquisition: 'bg-indigo-50 text-indigo-700 border-indigo-150',
                          Conversion: 'bg-rose-50 text-rose-700 border-rose-150',
                          Retention: 'bg-emerald-50 text-emerald-700 border-emerald-150',
                          'Brand/Product': 'bg-amber-50 text-amber-700 border-amber-150',
                          Analytics: 'bg-teal-50 text-teal-700 border-teal-150'
                        };
                        return (
                          <div key={sIdx} className="bg-white p-5 rounded-2xl border border-neutral-200 shadow-xs space-y-3.5 hover:border-[#0050cb]/20 transition-all">
                            <div className="flex justify-between items-start gap-4">
                              <h5 className="font-bold text-sm text-neutral-800 flex items-center gap-1.5">
                                <span className="w-1.5 h-1.5 bg-[#0050cb] rounded-full shrink-0"></span>
                                {skill.name}
                              </h5>
                              <span className={`text-[10px] px-2 py-0.5 rounded-full font-bold border ${catColors[skill.category] || 'bg-neutral-100 text-neutral-600'}`}>
                                {skill.category}
                              </span>
                            </div>
                            <p className="text-xs text-neutral-500 leading-relaxed">
                              {skill.description}
                            </p>
                            <div className="grid grid-cols-1 md:grid-cols-2 gap-4 pt-3 border-t border-dashed border-neutral-100 text-[11px]">
                              <div className="space-y-1">
                                <span className="text-neutral-400 font-bold block">推荐工具生态 (Tech Stack)：</span>
                                <div className="flex flex-wrap gap-1">
                                  {skill.recommendedTools.map((t, tIdx) => (
                                    <span key={tIdx} className="bg-neutral-100 text-neutral-600 px-2 py-0.5 rounded text-[10px] font-mono font-medium border border-neutral-200">
                                      {t}
                                    </span>
                                  ))}
                                </div>
                              </div>
                              <div className="space-y-1">
                                <span className="text-neutral-400 font-bold block">实操核心 KPI (Benchmark)：</span>
                                <span className="text-neutral-700 font-bold leading-normal">{skill.kpi}</span>
                              </div>
                            </div>
                          </div>
                        );
                      })}
                    </div>
                  )}

                  {/* Tab 2: AI Sandbox */}
                  {activePreviewTab === 'sandbox' && (
                    <div className="space-y-5 animate-fadeIn">
                      <div className="bg-emerald-50/50 p-4.5 rounded-2xl border border-emerald-100/60 space-y-1">
                        <h4 className="text-xs font-bold text-emerald-950">{detail.sandbox.title}</h4>
                        <p className="text-xs text-emerald-800/80 leading-relaxed">
                          {detail.sandbox.description}
                        </p>
                      </div>

                      <div className="space-y-3">
                        <label className="text-xs font-bold text-neutral-700 block">
                          {detail.sandbox.inputLabel}
                        </label>
                        <div className="flex flex-col sm:flex-row gap-2">
                          <input
                            type="text"
                            value={sandboxInput}
                            onChange={(e) => setSandboxInput(e.target.value)}
                            placeholder={detail.sandbox.placeholder}
                            className="flex-1 bg-white border border-neutral-200 rounded-xl px-4 py-3 text-xs focus:outline-none focus:ring-1 focus:ring-[#0050cb] focus:border-transparent transition-all"
                          />
                          <button
                            onClick={() => handleRunSandbox(previewingPlaybookId)}
                            disabled={isGeneratingSandbox}
                            className="px-5 py-3 bg-emerald-600 hover:bg-emerald-700 disabled:bg-neutral-200 text-white font-bold text-xs rounded-xl transition-all shadow-xs flex items-center justify-center gap-1.5 shrink-0 cursor-pointer"
                          >
                            <Sparkles size={14} className={isGeneratingSandbox ? 'animate-spin' : ''} />
                            <span>{isGeneratingSandbox ? '智能演算中...' : 'AI 技能试用'}</span>
                          </button>
                        </div>
                        <span className="text-[10px] text-neutral-400 block italic">（您可自由修改输入文字，生成极具杀伤力的商业文案/策略框架）</span>
                      </div>

                      {/* Sandbox Generation Results */}
                      <AnimatePresence mode="wait">
                        {isGeneratingSandbox && (
                          <motion.div 
                            initial={{ opacity: 0 }}
                            animate={{ opacity: 1 }}
                            exit={{ opacity: 0 }}
                            className="bg-neutral-50 p-8 rounded-2xl border border-neutral-150 border-dashed text-center space-y-2"
                          >
                            <div className="w-8 h-8 rounded-full border-2 border-emerald-600/30 border-t-emerald-600 animate-spin mx-auto"></div>
                            <p className="text-xs font-bold text-neutral-500 animate-pulse">
                              AI 正在模拟加载行业数据模型、校准 2026 最新平台算法分发规则...
                            </p>
                          </motion.div>
                        )}

                        {!isGeneratingSandbox && sandboxResult && (
                          <motion.div 
                            initial={{ opacity: 0, y: 10 }}
                            animate={{ opacity: 1, y: 0 }}
                            className="space-y-4"
                          >
                            <div className="flex items-center justify-between">
                              <span className="text-xs font-bold text-neutral-700 flex items-center gap-1">
                                <Terminal size={14} className="text-emerald-600" />
                                技能输出成果（直接可用于实战）：
                              </span>
                              <span className="text-[10px] text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded font-extrabold border border-emerald-200">
                                AHA MOMENT!
                              </span>
                            </div>

                            <div className="space-y-3">
                              {sandboxResult.map((resText, rIdx) => (
                                <div key={rIdx} className="bg-neutral-50 p-4.5 rounded-2xl border border-neutral-200 relative group hover:border-[#0050cb]/20 transition-all">
                                  <pre className="text-xs text-[#2b2d35] font-sans leading-relaxed whitespace-pre-wrap break-all pr-8">
                                    {resText}
                                  </pre>
                                  <button
                                    onClick={() => handleCopyText(resText, rIdx)}
                                    className="absolute top-4 right-4 p-1.5 bg-white border border-neutral-200 rounded-lg hover:border-[#0050cb] hover:text-[#0050cb] shadow-xs text-neutral-400 transition-all active:scale-95 cursor-pointer"
                                    title="复制到剪贴板"
                                  >
                                    {copiedIndex === rIdx ? <Check size={12} className="text-emerald-600" /> : <Copy size={12} />}
                                  </button>
                                  {copiedIndex === rIdx && (
                                    <span className="absolute top-12 right-4 text-[9px] bg-emerald-500 text-white px-1.5 py-0.5 rounded shadow-sm font-semibold animate-fadeIn">
                                      已复制
                                    </span>
                                  )}
                                </div>
                              ))}
                            </div>
                          </motion.div>
                        )}
                      </AnimatePresence>
                    </div>
                  )}
                </div>

                {/* Drawer Footer */}
                <div className="p-6 border-t border-neutral-200 bg-neutral-50 flex items-center justify-between gap-4">
                  <div className="text-[11px] text-neutral-500 leading-relaxed max-w-[280px] hidden sm:block">
                    方案满意？直接点击右侧即可一键启用并智能对齐本周增长任务。
                  </div>
                  <div className="flex gap-2 w-full sm:w-auto justify-end">
                    <button 
                      onClick={() => setPreviewingPlaybookId(null)}
                      className="px-4 py-2.5 bg-white hover:bg-neutral-100 text-neutral-700 font-bold text-xs rounded-xl transition-all border border-neutral-250 cursor-pointer"
                    >
                      关闭
                    </button>
                    <button 
                      onClick={() => {
                        setPreviewingPlaybookId(null);
                        setSelectedPlaybook(pb);
                      }}
                      className="px-4 py-2.5 bg-[#0050cb] hover:bg-[#003fa4] text-white font-bold text-xs rounded-xl transition-all shadow-sm active:scale-95 flex items-center gap-1 cursor-pointer"
                    >
                      <Zap size={12} className="fill-white" />
                      立即启用此方案
                    </button>
                  </div>
                </div>
              </motion.div>
            </div>
          );
        })()}
      </AnimatePresence>

      {/* Success Toast */}
      <AnimatePresence>
        {showSuccessToast && (
          <motion.div 
            initial={{ opacity: 0, y: 50, x: '-50%' }}
            animate={{ opacity: 1, y: 0, x: '-50%' }}
            exit={{ opacity: 0, y: 20, x: '-50%' }}
            className="fixed bottom-8 left-1/2 -translate-x-1/2 z-50 bg-neutral-900 text-white px-5 py-3.5 rounded-2xl shadow-2xl flex items-center gap-3 border border-white/10"
          >
            <div className="w-6 h-6 bg-emerald-500 rounded-full flex items-center justify-center text-white shrink-0">
              <Check size={14} className="stroke-[3]" />
            </div>
            <div className="text-xs">
              <p className="font-bold">Playbook 启用成功！</p>
              <p className="text-neutral-400 mt-0.5">AI 总监已开始针对您的周目标进行自动化重整规划。</p>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}

```

