# SkillEditor\.tsx

```TypeScript
import { useState, useRef, DragEvent, ChangeEvent } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  Home,
  Sparkles, 
  Save, 
  Send, 
  Check, 
  ChevronRight, 
  Smartphone,
  Eye,
  TrendingUp,
  Cpu,
  RefreshCw,
  Heart,
  MessageCircle,
  Bookmark,
  Share2,
  AlertTriangle,
  CheckCircle2,
  ShieldCheck,
  UploadCloud,
  FileText,
  Image as ImageIcon,
  Video as VideoIcon,
  Trash2,
  Sliders,
  Download,
  ExternalLink,
  Copy,
  Layers,
  Sparkle,
  Info,
  Flame,
  HelpCircle,
  X,
  FileSpreadsheet,
  CheckCircle,
  Clock
} from 'lucide-react';

interface SkillEditorProps {
  onGoBack: () => void;
  onGoHome: () => void;
}

type PlatformType = 'xhs' | 'dy' | 'sph' | 'gzh' | 'pyq';

interface AttachedFile {
  id: string;
  name: string;
  type: 'image' | 'video' | 'doc';
  url: string;
  size: string;
}

export default function SkillEditor({ onGoBack, onGoHome }: SkillEditorProps) {
  // Navigation workflow steps (now compact and clean)
  const steps = [
    { num: 1, name: '目标定位', status: 'completed' },
    { num: 2, name: '一源多用智分发', status: 'active' },
    { num: 3, name: '合规智能预审', status: 'upcoming' },
    { num: 4, name: '一键矩阵分发', status: 'upcoming' },
  ];

  // Modals visibility states
  const [showImportModal, setShowImportModal] = useState(false);
  const [showExportModal, setShowExportModal] = useState(false);

  // Selected format inside Export Modal
  const [selectedExportFormat, setSelectedExportFormat] = useState<'canva' | 'jianying' | 'download'>('canva');

  // Selected source/type inside Import Modal
  const [selectedImportType, setSelectedImportType] = useState<'docx' | 'url' | 'preset'>('preset');

  // Multi-platform optimized outputs
  const [platformContents, setPlatformContents] = useState({
    xhs: {
      title: '职场女性早春优选！这件桑蚕丝衬衫穿出高级感穿搭标杆 ✨',
      text: '谁说上班只能穿得枯燥乏味？这组极简真丝衬衫穿搭简直是职场的白月光！👔\n\n100%纯天然桑蚕丝材质，细腻的微光泽质感，贴肤穿舒适度拉满。搭配一条垂坠感极佳的西装直筒裤，极简冷色调搭配，不着痕迹地流露出高智感。\n\n高级利落的版型，无论是高管周会还是晚上的商务晚宴，都能让你轻松掌控全场！点击下方卡片获取专属原单推荐吧 🌿',
      tag: '重情绪 · 重干货',
      img: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=600&q=80',
      views: '3.4w+',
      ctr: '9.2%'
    },
    dy: {
      title: '3秒钟看清高级感差距！2026年爆款极简职场真丝穿搭指南',
      text: '【黄金5秒钩子起手：你还在穿松松垮垮的聚酯纤维衬衫上班吗？】\n\n【第一镜 · 特写】手指轻轻划过质地细腻的桑蚕丝表面，突出轻奢微光泽。\n【旁白口播】为什么隔壁总监的衬衫穿三年依然高级？秘密就在于100%桑蚕丝的垂坠工艺！\n【第二镜 · 穿搭展示】一整套利落冷色调真丝衬衫搭配直筒长裤。冷暖光线下呈现不同的高级金属缎光，气场瞬间两米八！\n\n【痛点收网】赶走廉价枯燥，职场精英就要穿出专业态度。戳下方购物车，现在领取同款重磅原单工厂立减券，看你还穿对没有！',
      tag: '重钩子 · 重节奏',
      img: 'https://images.unsplash.com/photo-1485462537746-965f33f7f6a7?auto=format&fit=crop&w=600&q=80',
      views: '12.8w+',
      ctr: '6.4%'
    },
    sph: {
      title: '外贸工厂主揭秘：如何挑选百搭且舒适的通勤丝绸衬衫',
      text: '大家好，我是GrowthPulse品牌主理人。在服装供应链摸爬滚打12年，我想跟各位知性职场女性分享一个大实话。\n\n一件好衣服，核心看面料、看剪裁、看骨架。\n\n今天给大家展示的这件衬衫，采用的是我们出口欧美的顶级100%桑蚕丝，不仅自带呼吸感，在透气防闷上是普通纤维的5倍。极简的利落剪裁，巧妙地隐藏肩颈卡点，同时冷色调色谱极其显白。\n\n如果你需要找一款能陪你出席任何重要场合的本命衬衫，欢迎点击视频下方的服务咨询，我们提供合规专属定制方案。',
      tag: '重专业 · 重私域引导',
      img: 'https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&fit=crop&w=600&q=80',
      views: '1.2w+',
      ctr: '11.8%'
    },
    gzh: {
      title: '那些穿搭体面的职场女性，为什么都偏爱桑蚕丝？',
      text: '在快节奏的都市职场中，穿搭往往是个人专业态度的无声延伸。\n\n很多人以为，职业装就是拘谨与千篇一律 of 黑白灰。但真正的体面，往往藏在面料的微光和垂坠的细节里。\n\n「面料骨架：天然100%桑蚕丝的尊严」\n真丝作为天然纤维之王，其富含 of 氨基酸具有天然亲肤、防过敏特质，能伴随呼吸提供恰到好处 of 恒温感。在多次摩擦后，依然保持高挺的版型与独特的绸光。\n\n「美学逻辑：利落剪裁与都市冷色调」\n针对都市25-35岁资深女性，极简的法式冷色调在视觉上极具镇静和掌控感。不仅修饰身型，更为高管决策场景赋予隐形底气。\n\n总结：如果你想拥有一件能穿出气场的终极真丝穿搭，可以关注下方服务，我们打通了自营工厂的直接供给链条，保证高性价比。',
      tag: '重逻辑 · 重转化',
      img: 'https://images.unsplash.com/photo-1509631179647-0177331693ae?auto=format&fit=crop&w=600&q=80',
      views: '8,500+',
      ctr: '14.2%'
    },
    pyq: {
      title: '早春朋友圈穿搭安利 ☕️',
      text: '今日早春私服上新 🌿\n100%天然桑蚕丝衬衫，上身一秒化身“高智感”冷冷风。法式利落剪裁，自带高级绸光，给需要气场的每个周一。自营工厂原单，只给懂品质的你。数量不多，看中的姐妹私我噢！✨',
      tag: '重信任 · 重成交',
      img: 'https://images.unsplash.com/photo-1490481651871-ab68de25d43d?auto=format&fit=crop&w=600&q=80',
      views: '朋友圈可见',
      ctr: '互动率高'
    }
  });

  // Editor states (automatically populated by AI extractor or manually adjusted)
  const [theme, setTheme] = useState('欧美风丝绸衬衫日常搭配');
  const [audience, setAudience] = useState('25-35 岁职业女性');
  const [sellingPoints, setSellingPoints] = useState('100%桑蚕丝顶级触感、极简冷色调高级感、剪裁利落垂坠。');
  const [style, setStyle] = useState('故事性');
  const [cta, setCta] = useState('点击左下角链接，获取同款高质感原单。');

  // Input states inside Import Modal
  const [rawInput, setRawInput] = useState('');
  const [importUrl, setImportUrl] = useState('');
  const [attachedFiles, setAttachedFiles] = useState<AttachedFile[]>([
    { id: '1', name: '欧美线早春高克重真丝企划案.docx', type: 'doc', url: '#', size: '2.4 MB' },
    { id: '2', name: '面料实拍极简冷调微光.jpg', type: 'image', url: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=400&q=80', size: '1.8 MB' }
  ]);
  const [isDragging, setIsDragging] = useState(false);
  const fileInputRef = useRef<HTMLInputElement>(null);

  // Benchmarked competing social media data
  const [benchmarks] = useState([
    { platform: '小红书', account: '大山贸易真丝自营', title: '为什么你穿几百的化纤见客户觉得掉价？', heat: '5.2w 赞', strategy: '面料对比击中廉价痛点' },
    { platform: '抖音', account: '老钱通勤衣橱', title: '3秒教你穿出职场松弛高级感', heat: '12.4w 播放', strategy: '细节微距特写缎面绸光' }
  ]);

  // Preview / Generation states
  const [isGenerating, setIsGenerating] = useState(false);
  const [activePlatform, setActivePlatform] = useState<PlatformType>('xhs');
  const [activeExtractStep, setActiveExtractStep] = useState<number | null>(null);

  // Compliance state
  const [isCheckingCompliance, setIsCheckingCompliance] = useState(false);
  const [complianceStatus, setComplianceStatus] = useState<'unchecked' | 'warning' | 'fixed'>('unchecked');

  // Media Editing States
  const [mediaFilter, setMediaFilter] = useState<'none' | 'cool' | 'warm' | 'vintage' | 'high-contrast'>('none');
  const [mediaCrop, setMediaCrop] = useState<'original' | '1:1' | '3:4' | '16:9'>('original');
  const [watermark, setWatermark] = useState('');
  const [videoTrimStart, setVideoTrimStart] = useState(15);
  const [videoTrimEnd, setVideoTrimEnd] = useState(85);

  // Export & Stitch States
  const [exportProgress, setExportProgress] = useState(0);
  const [exportStatusText, setExportStatusText] = useState('');
  const [isExporting, setIsExporting] = useState(false);

  // Toast
  const [toastMessage, setToastMessage] = useState<string | null>(null);

  const showToast = (msg: string) => {
    setToastMessage(msg);
    setTimeout(() => {
      setToastMessage(null);
    }, 3000);
  };

  // Drag & Drop Handlers for Import Modal
  const handleDragOver = (e: DragEvent) => {
    e.preventDefault();
    setIsDragging(true);
  };

  const handleDragLeave = () => {
    setIsDragging(false);
  };

  const handleDrop = (e: DragEvent) => {
    e.preventDefault();
    setIsDragging(false);
    if (e.dataTransfer.files && e.dataTransfer.files.length > 0) {
      addUploadedFiles(e.dataTransfer.files);
    }
  };

  const handleFileSelect = (e: ChangeEvent<HTMLInputElement>) => {
    if (e.target.files && e.target.files.length > 0) {
      addUploadedFiles(e.target.files);
    }
  };

  const addUploadedFiles = (files: FileList) => {
    const newFiles: AttachedFile[] = [];
    for (let i = 0; i < files.length; i++) {
      const file = files[i];
      let type: 'image' | 'video' | 'doc' = 'doc';
      if (file.type.startsWith('image/')) type = 'image';
      else if (file.type.startsWith('video/')) type = 'video';
      
      const sizeMB = (file.size / (1024 * 1024)).toFixed(1);
      const url = type === 'image' ? URL.createObjectURL(file) : '#';

      newFiles.push({
        id: Math.random().toString(),
        name: file.name,
        type,
        url,
        size: `${sizeMB} MB`
      });
    }
    setAttachedFiles([...attachedFiles, ...newFiles]);
    showToast(`成功添加了 ${files.length} 个产品素材文件`);
  };

  const removeFile = (id: string) => {
    setAttachedFiles(attachedFiles.filter(f => f.id !== id));
    showToast('已移除该素材文件');
  };

  // Preset quick importer inside Import Modal
  const handleLoadPresetTemplate = () => {
    setRawInput(
      '自营老钱风真丝女装线，主打抗皱易打理的顶级100%重磅桑蚕丝衬衫。目标群体为25-35岁一二线白领职场高管，主打冷调法式优雅。解决普通真丝容易起皱、难打理、洗涤繁琐的痛点，用我们专利“微免烫”工艺实现自然松弛体面。价格只要专柜的1/5，一件穿三年，自带高智微光泽。'
    );
    
    const hasDoc = attachedFiles.some(f => f.name.includes('微免烫技术企划书'));
    if (!hasDoc) {
      setAttachedFiles([
        ...attachedFiles,
        { id: 'import-1', name: '微免烫桑蚕丝复合机能技术企划书.pdf', type: 'doc', url: '#', size: '3.1 MB' },
        { id: 'import-2', name: '真丝衬衫摩擦防皱对比实拍.mp4', type: 'video', url: '#', size: '14.2 MB' }
      ]);
    }
    showToast('已自动装载“微免烫抗皱桑蚕丝衬衫”全套描述与研发图包！');
  };

  // AI Extraction & Auto generation Flow
  const handleAIExtractAndGenerate = () => {
    const hasRawInput = rawInput.trim().length > 0;
    const hasAttached = attachedFiles.length > 0;
    const hasUrl = importUrl.trim().length > 0;

    if (!hasRawInput && !hasAttached && !hasUrl) {
      alert('请先贴入产品描述、上传文档素材或输入外部链接，以便 AI 精准提炼大纲！');
      return;
    }

    setIsGenerating(true);
    setComplianceStatus('unchecked');
    setActiveExtractStep(0);

    const stepsTimers = [
      { step: 0, delay: 0 },
      { step: 1, delay: 700 },
      { step: 2, delay: 1400 },
      { step: 3, delay: 2100 }
    ];

    stepsTimers.forEach(({ step, delay }) => {
      setTimeout(() => {
        setActiveExtractStep(step);
      }, delay);
    });

    // Final finish and state populate
    setTimeout(() => {
      setIsGenerating(false);
      setActiveExtractStep(null);
      setShowImportModal(false); // Close Modal on success

      // 1. Core values extraction populate
      const isSilkTheme = rawInput.includes('桑蚕丝') || importUrl.includes('silk') || rawInput.includes('真丝');
      const extractedTheme = isSilkTheme ? '微免烫科技桑蚕丝职场美学' : '高智感极简通勤穿搭指南';
      const extractedAudience = '25-35 岁一二线都市高智感职场女性';
      const extractedSellingPoints = isSilkTheme 
        ? '专利“微免烫”免熨烫工艺、100%重磅桑蚕丝、冷感法式利落骨架、极致高性价比。'
        : '科技级抗起球工艺、通勤极致百搭、抗皱易打理。';
      const extractedCta = '点击卡片直达自营工厂原单，享限时首发 8 折。';

      setTheme(extractedTheme);
      setAudience(extractedAudience);
      setSellingPoints(extractedSellingPoints);
      setCta(extractedCta);

      // 2. Generate optimized copywriting based on raw details
      const updated = { ...platformContents };
      
      updated.xhs.title = `职场白月光！有了这件“微免烫”桑蚕丝衬衫，穿出不费力的高级感 🍃`;
      updated.xhs.text = `专门为【${extractedAudience}】定制的法式通勤穿搭法！\n\n很多人不穿真丝，是因为它太娇贵、洗一次起皱没法穿。但这件采用【${extractedSellingPoints.split('、')[0]}】，完美解决了真丝打理痛点！\n\n上身一秒化身“高智感”冷淡风，100%桑蚕丝独有的缎面缎光，简直是职场不着痕迹的底气。无论是见客还是周会，气场直接拉满！\n\n💡 搭配建议：冷调叠穿直筒长裤，利落显高。\n\n${extractedCta}`;
      updated.xhs.views = '4.1w+';
      updated.xhs.ctr = '10.4%';

      updated.dy.title = `为什么聪明白领上班绝不穿娇贵起皱的真丝？看这家工厂怎么降维反击！`;
      updated.dy.text = `【黄金5秒视觉钩子：模特单手大力揉搓真丝衬衫，铺平瞬间无痕复原，特写抗皱微免烫工艺】\n\n【旁白高能解说】为什么你买一千多的真丝衬衫洗一次就成抹布？因为你没选对工艺！这件针对【${extractedAudience}】量身打造的高智感本命衬衫：\n\n① 100%纯天然重磅桑蚕丝，自带冰凉骨架；\n② 【${extractedSellingPoints.split('、')[0]}】专利，机洗不皱！\n\n【收网转化】专柜1/5的自营工厂底价，戳下方一键获取！`;
      updated.dy.views = '16.5w+';
      updated.dy.ctr = '7.1%';

      updated.sph.title = `外贸主理人揭秘：避坑真丝，2026年白领为什么偏爱“抗褶重磅桑蚕丝”`;
      updated.sph.text = `各位知性白领，我是GrowthPulse主理人敏敏。以前大家都说真丝好看但太娇贵，没空熨烫。今天带给你们的是自营欧美的黑科技免熨烫100%桑蚕丝。\n\n保留了桑蚕丝高级的呼吸绸光与珍珠粉末光泽，剪裁上做了专门针对高智感通勤的利落肩颈，不累赘、极显白。解决你们所有的痛点！欢迎点击右下方了解我们工厂原单供给！`;
      updated.sph.views = '2.3w+';
      updated.sph.ctr = '13.1%';

      updated.gzh.title = `那些在职场穿得体面又有干练劲的女性，都在偷偷穿什么？`;
      updated.gzh.text = `在通勤节奏极快的都市职场，穿搭不仅是体面，更是个人高效精力和高智商的表现。\n\n为什么有些精英女性总是能一整天保持不折不褶的优雅？她们的衣柜秘密在于科技真丝面料。\n\n「科技重塑：100%重磅桑蚕丝的微免烫救赎」\n传统桑蚕丝一旦坐久了，肚子、手肘立刻隆起尴尬折痕，瞬间打折高阶质感。我们采用的核心【${extractedSellingPoints.split('、')[0]}】极高地还原了重磅真丝的垂坠性与光泽感，且极易打理。\n\n「穿搭美学：冷感冷调与法式利落感」\n专为【${extractedAudience}】量身设计的冷色调谱，在视觉上赋予极致理智和决断气场。\n\n如果你需要找寻这样一件无需呵护的战衣，点下方卡片预约您的专属现货原单。`;
      updated.gzh.views = '1.2w+';
      updated.gzh.ctr = '15.5%';

      updated.pyq.title = `早春都市高智感穿搭安利 ☕️`;
      updated.pyq.text = `今日早春私服：100%纯桑蚕丝 + 微免烫抗褶黑科技。上身两秒化身不费力的冷调法式。专为大忙人准备的松弛优雅，自营工厂直接发货，品质只多不少。数量非常有限，私我先留！✨`;
      updated.pyq.views = '朋友圈可见';
      updated.pyq.ctr = '极高';

      setPlatformContents(updated);
      showToast('🤖 AI 引擎提炼分析完成！全套营销大纲与各渠道宣发脚本已就绪');
    }, 2800);
  };

  // Modifying active platform text instantly updates the simulated view
  const handlePlatformContentChange = (field: 'title' | 'text', value: string) => {
    const updated = { ...platformContents };
    updated[activePlatform][field] = value;
    setPlatformContents(updated);
  };

  // Run regulatory pre-audit
  const handleRunComplianceCheck = () => {
    setIsCheckingCompliance(true);
    setTimeout(() => {
      setIsCheckingCompliance(false);
      setComplianceStatus('warning');
      showToast('审核完毕！检测出个别平台敏感修饰词语，建议净化');
    }, 1200);
  };

  // Auto-purify advertising forbidden words
  const handleAutoFixCompliance = () => {
    setIsCheckingCompliance(true);
    setTimeout(() => {
      setIsCheckingCompliance(false);
      setComplianceStatus('fixed');
      
      const updated = { ...platformContents };
      // Replace sensitive words
      Object.keys(updated).forEach((key) => {
        const pk = key as PlatformType;
        updated[pk].title = updated[pk].title.replace('天花板', '穿搭标杆').replace('第一', '优选');
      });
      setPlatformContents(updated);
      showToast('✨ 广告违规词已一键完成无风险替换，合规等级升级为 A 级！');
    }, 1000);
  };

  // CSS Filter styles mapping for simulator
  const getFilterCSS = () => {
    switch (mediaFilter) {
      case 'cool': return 'contrast-105 brightness-105 saturate-[0.85] hue-rotate-[5deg]';
      case 'warm': return 'sepia-[0.18] contrast-102 brightness-103 saturate-110';
      case 'vintage': return 'sepia-[0.35] brightness-95 contrast-95';
      case 'high-contrast': return 'contrast-[1.18] brightness-[1.05] saturate-110';
      default: return '';
    }
  };

  // Crop Aspect Ratio Tailwind mapping
  const getCropAspectCSS = () => {
    switch (mediaCrop) {
      case '1:1': return 'aspect-square';
      case '3:4': return 'aspect-[3/4]';
      case '16:9': return 'aspect-[16/9]';
      default: return 'aspect-square';
    }
  };

  // Process selected format inside Export modal
  const handleConfirmExport = () => {
    setIsExporting(true);
    setExportProgress(10);
    
    if (selectedExportFormat === 'canva') {
      setExportStatusText('正在解构当前各平台的配图画布与文字图层...');
      setTimeout(() => { setExportProgress(35); setExportStatusText('正在与 Canva 协同 API 握手并同步高精度媒体文件...'); }, 600);
      setTimeout(() => { setExportProgress(65); setExportStatusText('正在将一源数据、标题及卖点封装，一键注入画布排版模版...'); }, 1300);
      setTimeout(() => { setExportProgress(90); setExportStatusText('正在完成最后的无损图层映射与联合通道校验...'); }, 2000);
      setTimeout(() => { 
        setExportProgress(100); 
        setExportStatusText('图层无损同步成功！可在 Canva 编辑器中完成最后的可视化包装与精修。');
        setIsExporting(false);
        showToast('🎨 图层数据已成功注入 Canva，可开始视觉设计！');
      }, 2700);
    } else if (selectedExportFormat === 'jianying') {
      setExportStatusText('正在解压当前渠道视频口播脚本时间轴与音频多轨参数...');
      setTimeout(() => { setExportProgress(40); setExportStatusText('正在同步模特视频实拍轨、音轨以及 AI 匹配的高端 BGM 帧调...'); }, 750);
      setTimeout(() => { setExportProgress(75); setExportStatusText('正在将提炼生成的口播文案自动转换为全时间轴中英双语字幕轨...'); }, 1400);
      setTimeout(() => { setExportProgress(95); setExportStatusText('正在打包并推送剪映智能工程草稿包 (Draft Suite Project)...'); }, 2050);
      setTimeout(() => { 
        setExportProgress(100); 
        setExportStatusText('多轨剪辑工程同步成功！已直接在您的本地/网页剪映 Drafts 草稿列表中就绪。');
        setIsExporting(false);
        showToast('🎬 剪映多轨道时间轴工程无损同步完成！');
      }, 2700);
    } else {
      setExportStatusText('正在打包当前平台文案、大纲脚本及已选滤镜的配图包...');
      setTimeout(() => { setExportProgress(50); setExportStatusText('正在对高清素材图片/视频进行无损打包压缩，转换脚本格式为 TXT/MD...'); }, 600);
      setTimeout(() => { 
        setExportProgress(100); 
        setExportStatusText('备份离线素材包打包完成！已触发系统下载：[growthpulse_matrix_assets.zip]');
        setIsExporting(false);
        
        // Immediate file download simulation
        const element = document.createElement('a');
        const file = new Blob([`平台: ${activePlatform}\n标题: ${platformContents[activePlatform].title}\n\n内容:\n${platformContents[activePlatform].text}`], {type: 'text/plain'});
        element.href = URL.createObjectURL(file);
        element.download = `${activePlatform}_marketing_copy.txt`;
        document.body.appendChild(element);
        element.click();
        document.body.removeChild(element);
        showToast('📥 离线备份包已成功下载到您的设备！');
      }, 1500);
    }
  };

  const handleCopyText = () => {
    navigator.clipboard.writeText(platformContents[activePlatform].text);
    showToast('📋 已复制当前渠道文案脚本！');
  };

  return (
    <div id="skill-editor-root" className="bg-[#f5f8fc] min-h-screen text-[#1e293b] font-sans pb-16 selection:bg-[#0050cb]/15 relative">
      
      {/* SUCCESS TOAST MESSAGE */}
      <AnimatePresence>
        {toastMessage && (
          <motion.div 
            initial={{ opacity: 0, y: -20, x: '-50%' }}
            animate={{ opacity: 1, y: 0, x: '-50%' }}
            exit={{ opacity: 0, y: -20, x: '-50%' }}
            className="fixed top-6 left-1/2 -translate-x-1/2 z-50 bg-[#0f172a] text-white px-5 py-3 rounded-2xl shadow-xl flex items-center gap-2.5 text-xs font-bold border border-white/10"
          >
            <span className="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            <span>{toastMessage}</span>
          </motion.div>
        )}
      </AnimatePresence>

      {/* Top Header */}
      <header className="bg-white border-b border-[#e2e8f0] sticky top-0 z-40 shadow-xs">
        <div className="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <button 
              onClick={onGoBack}
              className="p-1.5 hover:bg-slate-100 text-slate-600 hover:text-[#0050cb] rounded-lg transition-all flex items-center gap-1.5 text-xs font-semibold cursor-pointer"
              title="返回"
            >
              <ArrowLeft size={16} />
              <span>返回</span>
            </button>
            <button 
              onClick={onGoHome}
              className="p-1.5 hover:bg-slate-100 text-slate-600 hover:text-[#0050cb] rounded-lg transition-all flex items-center gap-1.5 text-xs font-semibold cursor-pointer"
              title="首页"
            >
              <Home size={16} />
              <span>首页</span>
            </button>
            <div className="h-4 w-px bg-slate-200 mx-1"></div>
            {/* Breadcrumb */}
            <div className="flex items-center gap-1.5 text-xs font-semibold text-slate-500">
              <span className="hover:text-slate-800 transition-colors">GrowthPulse 增长中心</span>
              <ChevronRight size={12} className="text-slate-400" />
              <span className="text-[#0050cb] font-bold">一源多用智能分发工作台</span>
            </div>
          </div>

          <div className="flex items-center gap-2.5">
            {/* Header Import Button */}
            <button 
              onClick={() => {
                setExportProgress(0);
                setExportStatusText('');
                setShowImportModal(true);
              }}
              className="px-4 py-1.5 bg-[#0050cb]/5 hover:bg-[#0050cb]/10 text-[#0050cb] border border-[#0050cb]/20 font-bold text-xs rounded-xl transition-colors flex items-center gap-1.5 cursor-pointer"
            >
              <UploadCloud size={14} />
              <span>导入素材</span>
            </button>

            {/* Header Export Button (Screenshot Style) */}
            <button 
              onClick={() => {
                setExportProgress(0);
                setExportStatusText('');
                setShowExportModal(true);
              }}
              className="px-4 py-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-300 font-extrabold text-xs rounded-xl shadow-xs transition-all flex items-center gap-1.5 active:scale-95 cursor-pointer"
            >
              <ExternalLink size={14} className="text-slate-500" />
              <span>导出方案</span>
            </button>

            <div className="w-px h-6 bg-slate-200 mx-1"></div>

            <button 
              onClick={() => showToast('已成功保存当前一源营销方案到您的多用营销模板库！')}
              className="px-3.5 py-1.5 hover:bg-slate-50 text-slate-600 font-bold text-xs rounded-xl border border-slate-200 transition-colors flex items-center gap-1.5 cursor-pointer"
            >
              <Save size={13} />
              <span>保存模板</span>
            </button>

            <button 
              onClick={() => alert('已一键智能分发至各大平台：小红书、抖音、微信视频号后台，等待确认发布！')}
              className="px-4 py-1.5 bg-[#0050cb] hover:bg-[#0040a3] text-white font-bold text-xs rounded-xl shadow-md shadow-[#0050cb]/10 transition-all flex items-center gap-1.5 active:scale-95 cursor-pointer"
            >
              <Send size={13} />
              <span>一键矩阵分发</span>
            </button>
          </div>
        </div>
      </header>

      {/* Main Workspace Layout */}
      <main className="max-w-7xl mx-auto px-6 py-6 space-y-6">
        
        {/* Modern Workflow Step Banner */}
        <div className="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div className="space-y-0.5">
            <span className="text-[10px] font-bold text-[#0050cb] tracking-wider uppercase">WORKFLOW PIPELINE</span>
            <h1 className="text-sm font-extrabold text-[#0f172a] flex items-center gap-1.5">
              <Cpu size={15} className="text-[#0050cb]" />
              一源多用智能换能与矩阵分发舱
            </h1>
          </div>
          
          {/* Workflow progress beads */}
          <div className="flex flex-wrap items-center gap-2 md:gap-4 justify-end">
            {steps.map((step, idx) => (
              <div key={step.name} className="flex items-center gap-2">
                <div className={`flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-bold transition-all ${
                  step.status === 'completed'
                    ? 'bg-emerald-50 text-emerald-700 border border-emerald-200/50'
                    : step.status === 'active'
                    ? 'bg-[#0050cb] text-white shadow-xs'
                    : 'bg-slate-50 text-slate-400 border border-slate-100'
                }`}>
                  <span className={`w-3.5 h-3.5 rounded-full flex items-center justify-center text-[9px] ${
                    step.status === 'active' ? 'bg-white text-[#0050cb]' : ''
                  }`}>
                    {step.status === 'completed' ? '✓' : step.num}
                  </span>
                  <span>{step.name}</span>
                </div>
                {idx < steps.length - 1 && (
                  <ChevronRight size={11} className="text-slate-300" />
                )}
              </div>
            ))}
          </div>
        </div>

        {/* Clean, Modular 3-Column Responsive Dashboard Layout */}
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          
          {/* COLUMN 1: AI 提取大纲 & 核心要素 (4 of 12 cols) */}
          <section id="column-ai-outline" className="lg:col-span-4 bg-white rounded-3xl border border-slate-200 shadow-xs p-5 flex flex-col justify-between space-y-6">
            
            <div className="space-y-5">
              {/* Header */}
              <div className="flex justify-between items-center border-b border-slate-100 pb-3">
                <div className="space-y-0.5">
                  <span className="text-[10px] font-bold text-slate-400 uppercase">Outline & Values</span>
                  <h2 className="text-sm font-bold text-[#0f172a] flex items-center gap-1.5">
                    <Sparkles size={14} className="text-[#0050cb]" />
                    ① AI 提取大纲 & 核心要素
                  </h2>
                </div>
                <button 
                  onClick={() => setShowImportModal(true)}
                  className="text-[10px] text-[#0050cb] hover:underline font-bold flex items-center gap-0.5 cursor-pointer"
                >
                  <UploadCloud size={11} />
                  <span>重新导入素材</span>
                </button>
              </div>

              {/* Editable elements of the extracted AI core values */}
              <div className="space-y-4">
                {/* Theme field */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-600 flex justify-between items-center">
                    <span>产品核心主题</span>
                    <span className="text-[9px] text-emerald-600 font-bold bg-emerald-50 px-1.5 py-0.5 rounded-md border border-emerald-100">AI 精准对齐</span>
                  </label>
                  <input 
                    type="text"
                    value={theme}
                    onChange={(e) => setTheme(e.target.value)}
                    className="w-full bg-slate-50 hover:bg-slate-100/50 focus:bg-white text-xs px-3 py-2.5 rounded-xl border border-slate-200 focus:border-[#0050cb] outline-none font-semibold text-slate-800 transition-colors"
                  />
                </div>

                {/* Audience field */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-600 block">目标定位人群</label>
                  <input 
                    type="text"
                    value={audience}
                    onChange={(e) => setAudience(e.target.value)}
                    className="w-full bg-slate-50 hover:bg-slate-100/50 focus:bg-white text-xs px-3 py-2.5 rounded-xl border border-slate-200 focus:border-[#0050cb] outline-none font-semibold text-slate-800 transition-colors"
                  />
                </div>

                {/* Selling points list field */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-600 block">差异化卖点核心库</label>
                  <textarea 
                    rows={3}
                    value={sellingPoints}
                    onChange={(e) => setSellingPoints(e.target.value)}
                    className="w-full bg-slate-50 hover:bg-slate-100/50 focus:bg-white text-xs px-3 py-2 rounded-xl border border-slate-200 focus:border-[#0050cb] outline-none font-medium text-slate-700 transition-colors resize-none leading-relaxed"
                  />
                </div>

                {/* Writing Style selection */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-600 block">基础拟合风格</label>
                  <div className="grid grid-cols-2 gap-1.5 p-1 bg-slate-50 border border-slate-150 rounded-xl">
                    {['干货教学', '故事性', '测评吐槽', '高逼格'].map((styleName) => (
                      <button
                        key={styleName}
                        type="button"
                        onClick={() => {
                          setStyle(styleName);
                          showToast(`已切换写作基础拟合风格为：${styleName}`);
                        }}
                        className={`py-1.5 text-[10px] font-bold rounded-lg transition-all cursor-pointer ${
                          style === styleName
                            ? 'bg-[#0050cb] text-white shadow-xs'
                            : 'text-slate-500 hover:text-slate-800 hover:bg-slate-100'
                        }`}
                      >
                        {styleName}
                      </button>
                    ))}
                  </div>
                </div>

                {/* CTA Action Instruction */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-600 block">转化行动指令 (CTA)</label>
                  <input 
                    type="text"
                    value={cta}
                    onChange={(e) => setCta(e.target.value)}
                    className="w-full bg-slate-50 hover:bg-slate-100/50 focus:bg-white text-xs px-3 py-2.5 rounded-xl border border-slate-200 focus:border-[#0050cb] outline-none font-semibold text-slate-800 transition-colors"
                  />
                </div>
              </div>
            </div>

            {/* Strategic Advice Widget inside Column 1 */}
            <div className="bg-slate-50 rounded-2xl border border-slate-200/60 p-3.5 space-y-2.5">
              <div className="flex items-center gap-1 text-xs font-extrabold text-[#0050cb]">
                <Flame size={13} className="text-orange-500 fill-orange-500" />
                <span>一源智囊推荐策略</span>
              </div>
              <p className="text-[10px] text-slate-500 leading-relaxed">
                当前大纲已锁定<strong>都市白领冷淡风</strong>美学特征。建议在小红书突出精细面料与情绪价值，抖音通过前5秒无损抗皱实测展现机能差异，公众号主打审美高维认知。
              </p>
              
              {/* Trigger re-extraction block */}
              <button 
                onClick={() => {
                  setIsGenerating(true);
                  setTimeout(() => {
                    setIsGenerating(false);
                    showToast('已完成对核心大纲修改参数的智能全网重绘！');
                  }, 900);
                }}
                className="w-full py-2 bg-gradient-to-r from-[#0050cb] to-blue-600 text-white font-extrabold text-[10px] rounded-xl hover:from-[#0040a3] hover:to-blue-700 transition-colors flex items-center justify-center gap-1.5 shadow-xs cursor-pointer"
              >
                <RefreshCw size={11} className={isGenerating ? 'animate-spin' : ''} />
                <span>更新大纲参数并智渲五路文案</span>
              </button>
            </div>

          </section>

          {/* COLUMN 2: 文案与脚本精编舱 (4 of 12 cols) */}
          <section id="column-copywrite-editor" className="lg:col-span-4 bg-white rounded-3xl border border-slate-200 shadow-xs p-5 flex flex-col justify-between space-y-4">
            
            <div className="space-y-4 flex-1 flex flex-col justify-between">
              {/* Header */}
              <div className="flex justify-between items-center border-b border-slate-100 pb-3">
                <div className="space-y-0.5">
                  <span className="text-[10px] font-bold text-slate-400 uppercase">Copywriting Editor</span>
                  <h2 className="text-sm font-bold text-[#0f172a] flex items-center gap-1.5">
                    <FileText size={14} className="text-[#0050cb]" />
                    ② 各渠道文案与口播精修
                  </h2>
                </div>
              </div>

              {/* Segmented control to pick channel */}
              <div className="grid grid-cols-5 bg-slate-100 p-1 rounded-xl border border-slate-150 shrink-0">
                {[
                  { id: 'xhs', name: '红书' },
                  { id: 'dy', name: '抖音' },
                  { id: 'sph', name: '视频号' },
                  { id: 'gzh', name: '公众号' },
                  { id: 'pyq', name: '朋友圈' }
                ].map((p) => (
                  <button
                    key={p.id}
                    onClick={() => {
                      setActivePlatform(p.id as PlatformType);
                      showToast(`已载入 ${p.name} 独享脚本算法推荐模版`);
                    }}
                    className={`py-1 text-[10px] font-extrabold rounded-lg transition-all text-center cursor-pointer ${
                      activePlatform === p.id 
                        ? 'bg-[#0050cb] text-white shadow-xs' 
                        : 'text-slate-600 hover:text-slate-900 hover:bg-slate-200/50'
                    }`}
                  >
                    {p.name}
                  </button>
                ))}
              </div>

              {/* Copywriter Editor Fields (Title & Content) */}
              <div className="space-y-4 flex-1 flex flex-col justify-start">
                {/* Title */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-500 block">发布主标题 (Title)</label>
                  <input 
                    type="text"
                    value={platformContents[activePlatform].title}
                    onChange={(e) => handlePlatformContentChange('title', e.target.value)}
                    className="w-full bg-slate-50 hover:bg-slate-100/40 focus:bg-white border border-slate-200 focus:border-[#0050cb] rounded-xl px-3 py-2.5 font-bold text-slate-850 focus:outline-none transition-all text-xs"
                    placeholder="输入该渠道的主打爆款标题"
                  />
                </div>

                {/* Content Textarea */}
                <div className="space-y-1.5 flex-grow flex flex-col">
                  <div className="flex justify-between items-center">
                    <label className="text-xs font-bold text-slate-500">
                      {activePlatform === 'dy' || activePlatform === 'sph' ? '分镜口播/文案脚本 (Script)' : '推广文章/正文描述 (Content)'}
                    </label>
                    <span className="text-[10px] text-slate-400 font-bold">{platformContents[activePlatform].text.length} 字</span>
                  </div>
                  <textarea 
                    value={platformContents[activePlatform].text}
                    onChange={(e) => handlePlatformContentChange('text', e.target.value)}
                    className="w-full flex-grow bg-slate-50 hover:bg-slate-100/40 focus:bg-white border border-slate-200 focus:border-[#0050cb] rounded-xl px-3 py-2.5 text-xs font-semibold text-slate-700 focus:outline-none transition-all leading-relaxed whitespace-pre-wrap font-sans resize-none h-[220px]"
                    placeholder="在此编写详细发布正文..."
                  />
                </div>
              </div>

              {/* Copy button */}
              <button 
                onClick={handleCopyText}
                className="w-full py-2 bg-slate-100 hover:bg-[#0050cb]/5 border border-slate-200 text-[#0050cb] font-bold text-xs rounded-xl transition-all flex items-center justify-center gap-1.5 cursor-pointer"
              >
                <Copy size={12} />
                <span>复制当前渠道整段文案</span>
              </button>
            </div>

            {/* Smart Compliance audit panel integrated cleanly at bottom */}
            <div className="pt-4 border-t border-slate-100 space-y-2.5">
              <div className="flex justify-between items-center text-xs font-extrabold">
                <span className="text-slate-600 flex items-center gap-1">
                  <ShieldCheck size={14} className="text-[#0050cb]" />
                  合规风控智能检测
                </span>
                {complianceStatus === 'fixed' ? (
                  <span className="text-[9px] bg-emerald-50 text-emerald-700 px-1.5 py-0.5 rounded-md font-bold border border-emerald-100">完全合规 (Class A)</span>
                ) : complianceStatus === 'warning' ? (
                  <span className="text-[9px] bg-amber-50 text-amber-700 px-1.5 py-0.5 rounded-md font-bold border border-amber-100">高敏感修饰词警告</span>
                ) : (
                  <span className="text-[9px] bg-slate-100 text-slate-500 px-1.5 py-0.5 rounded-md font-bold">待预审</span>
                )}
              </div>

              <AnimatePresence mode="wait">
                {complianceStatus === 'unchecked' && (
                  <button
                    onClick={handleRunComplianceCheck}
                    disabled={isCheckingCompliance}
                    className="w-full py-2 bg-slate-50 hover:bg-[#0050cb]/5 border border-slate-200 text-slate-600 hover:text-[#0050cb] font-bold text-[11px] rounded-xl transition-all flex items-center justify-center gap-1 cursor-pointer"
                  >
                    {isCheckingCompliance ? (
                      <>
                        <RefreshCw className="animate-spin text-[#0050cb]" size={11} />
                        <span>正比对全网广告合规库中...</span>
                      </>
                    ) : (
                      <>
                        <ShieldCheck size={12} />
                        <span>一键发起安全预审</span>
                      </>
                    )}
                  </button>
                )}

                {complianceStatus === 'warning' && (
                  <motion.div 
                    initial={{ opacity: 0, y: 5 }}
                    animate={{ opacity: 1, y: 0 }}
                    className="space-y-2 text-[11px]"
                  >
                    <div className="bg-amber-50 border border-amber-100 p-2.5 rounded-xl text-amber-800 leading-normal font-medium">
                      检测出平台极限词 <strong>【天花板】</strong> 与虚假夸大 <strong>【第一件】</strong>。
                    </div>
                    <button
                      onClick={handleAutoFixCompliance}
                      className="w-full py-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl transition-all flex items-center justify-center gap-1.5 cursor-pointer shadow-xs"
                    >
                      <Sparkles size={11} className="fill-white" />
                      <span>一键自动净化与去痕润色</span>
                    </button>
                  </motion.div>
                )}

                {complianceStatus === 'fixed' && (
                  <motion.div 
                    initial={{ opacity: 0 }}
                    animate={{ opacity: 1 }}
                    className="bg-emerald-50 border border-emerald-100 p-2.5 rounded-xl text-[11px] text-emerald-800 font-medium"
                  >
                    已成功将高敏极限词无感净化，合规评级提升至最高 A 级，全网矩阵分发安全畅通！
                  </motion.div>
                )}
              </AnimatePresence>
            </div>

          </section>

          {/* COLUMN 3: 实时模拟渲染 & 媒介优化 (4 of 12 cols) */}
          <section id="column-device-rendering" className="lg:col-span-4 bg-white rounded-3xl border border-slate-200 shadow-xs p-5 flex flex-col justify-between space-y-5">
            
            <div className="space-y-4">
              {/* Header */}
              <div className="flex justify-between items-center border-b border-slate-100 pb-3">
                <div className="space-y-0.5">
                  <span className="text-[10px] font-bold text-slate-400 uppercase">Realtime Rendering</span>
                  <h2 className="text-sm font-bold text-[#0f172a] flex items-center gap-1.5">
                    <Smartphone size={14} className="text-[#0050cb]" />
                    ③ 渠道高保真渲染预览
                  </h2>
                </div>
                <div className="flex items-center gap-1 text-[11px] text-[#0050cb] font-bold">
                  <Eye size={12} />
                  <span>实时渲染</span>
                </div>
              </div>

              {/* Smartphone Device Simulator Model */}
              <div className="bg-[#0f172a] p-3 rounded-[36px] shadow-lg max-w-[270px] mx-auto border-4 border-slate-800 relative overflow-hidden flex flex-col justify-between w-full h-[360px]">
                
                {/* Screen frame */}
                <div className="bg-white rounded-[26px] overflow-hidden flex flex-col justify-between flex-grow relative shadow-inner">
                  
                  {/* Status Bar */}
                  <div className="bg-slate-50 px-3 py-1 border-b border-slate-100 flex justify-between items-center text-[7px] text-slate-400 font-bold shrink-0">
                    <span>9:41</span>
                    <div className="w-10 h-3 bg-black rounded-full absolute left-1/2 -translate-x-1/2 top-1.5 flex items-center justify-center">
                      <span className="w-1 h-1 bg-slate-900 rounded-full"></span>
                    </div>
                    <div className="flex items-center gap-0.5">
                      <span className="w-2 h-1 bg-slate-400 rounded-xs"></span>
                    </div>
                  </div>

                  {/* Rendering Content Area depending on selected activePlatform */}
                  <div className="flex-grow overflow-y-auto p-2.5 space-y-2 text-[11px] scrollbar-none">
                    
                    {/* XHS PREVIEW */}
                    {activePlatform === 'xhs' && (
                      <div className="space-y-2 animate-fadeIn">
                        <div className={`relative ${getCropAspectCSS()} w-full rounded-xl overflow-hidden bg-slate-100 border border-slate-150 shadow-xs transition-all`}>
                          <img 
                            alt="Xhs cover" 
                            className={`w-full h-full object-cover transition-all ${getFilterCSS()}`} 
                            src={platformContents.xhs.img}
                            referrerPolicy="no-referrer"
                          />
                          {watermark && (
                            <div className="absolute bottom-1 right-1 bg-black/60 text-white text-[6px] px-1 py-0.5 rounded font-extrabold backdrop-blur-xs">
                              {watermark}
                            </div>
                          )}
                        </div>
                        <div className="space-y-0.5">
                          <h4 className="font-extrabold text-[11px] text-slate-900 leading-tight">{platformContents.xhs.title}</h4>
                          <p className="text-slate-600 text-[9px] leading-relaxed whitespace-pre-wrap truncate-3-lines">{platformContents.xhs.text}</p>
                          <p className="text-[#0050cb] text-[8px] font-bold">#职场穿得体面 #桑蚕丝衬衫 #欧美优雅</p>
                        </div>
                      </div>
                    )}

                    {/* DY PREVIEW */}
                    {activePlatform === 'dy' && (
                      <div className="bg-[#090b11] rounded-xl p-2.5 text-white text-[9px] aspect-[9/16] flex flex-col justify-between relative overflow-hidden h-full min-h-[290px] animate-fadeIn">
                        <img 
                          alt="Dy background" 
                          src={platformContents.dy.img}
                          className={`absolute inset-0 w-full h-full object-cover opacity-50 blur-[0.5px] transition-all ${getFilterCSS()}`}
                          referrerPolicy="no-referrer"
                        />
                        <div className="absolute inset-0 bg-gradient-to-t from-black/90 via-transparent to-black/20"></div>
                        
                        <div className="relative z-10 flex justify-between text-[7px] font-extrabold text-white/55">
                          <span>推荐</span>
                          <span>同城</span>
                        </div>

                        {watermark && (
                          <div className="absolute top-7 left-2 z-10 bg-rose-600 text-white text-[6px] font-extrabold px-1 py-0.5 rounded">
                            {watermark}
                          </div>
                        )}

                        <div className="relative z-10 space-y-1 mt-auto">
                          <p className="font-extrabold text-[10px] text-[#00e3ff] leading-tight truncate">{platformContents.dy.title}</p>
                          <div className="bg-black/45 backdrop-blur-xs p-1.5 rounded-lg border border-white/10 max-h-[100px] overflow-y-auto">
                            <p className="text-[8px] text-white/90 leading-relaxed whitespace-pre-wrap">{platformContents.dy.text}</p>
                          </div>
                        </div>
                      </div>
                    )}

                    {/* SPH PREVIEW */}
                    {activePlatform === 'sph' && (
                      <div className="space-y-2 animate-fadeIn">
                        <div className="relative aspect-video w-full rounded-lg overflow-hidden bg-black border border-slate-900">
                          <img 
                            alt="Sph view" 
                            src={platformContents.sph.img}
                            className={`w-full h-full object-cover opacity-85 transition-all ${getFilterCSS()}`}
                            referrerPolicy="no-referrer"
                          />
                          {watermark && (
                            <div className="absolute top-1 left-1 bg-[#0050cb] text-white text-[6px] px-1 rounded font-bold">
                              {watermark}
                            </div>
                          )}
                          <div className="absolute inset-0 flex items-center justify-center">
                            <div className="w-6 h-6 rounded-full bg-white/35 backdrop-blur-xs border border-white/40 flex items-center justify-center text-white text-[8px]">
                              ▶
                            </div>
                          </div>
                        </div>
                        <div className="space-y-0.5">
                          <span className="text-[8px] font-extrabold text-[#0050cb]">@GrowthPulse主理人</span>
                          <h4 className="font-extrabold text-[10px] text-slate-800 leading-tight truncate">{platformContents.sph.title}</h4>
                          <p className="text-slate-500 text-[9px] leading-relaxed whitespace-pre-wrap truncate-3-lines">{platformContents.sph.text}</p>
                        </div>
                      </div>
                    )}

                    {/* GZH PREVIEW */}
                    {activePlatform === 'gzh' && (
                      <div className="space-y-2 animate-fadeIn">
                        <div className="aspect-[2/1] w-full rounded-lg overflow-hidden relative border border-slate-100">
                          <img 
                            alt="Gzh view" 
                            src={platformContents.gzh.img}
                            className={`w-full h-full object-cover transition-all ${getFilterCSS()}`}
                            referrerPolicy="no-referrer"
                          />
                          {watermark && (
                            <div className="absolute bottom-1 left-1 bg-black/60 text-white text-[6px] px-1 rounded">
                              {watermark}
                            </div>
                          )}
                        </div>
                        <div className="space-y-1">
                          <h3 className="font-extrabold text-[10px] text-slate-900 leading-tight">{platformContents.gzh.title}</h3>
                          <div className="flex items-center gap-1 text-[7px] text-slate-400">
                            <span className="font-bold text-[#0050cb]">GP 品牌智驾</span>
                            <span>刚刚</span>
                          </div>
                          <p className="text-slate-500 text-[9px] leading-relaxed whitespace-pre-wrap truncate-4-lines">{platformContents.gzh.text}</p>
                        </div>
                      </div>
                    )}

                    {/* PYQ PREVIEW */}
                    {activePlatform === 'pyq' && (
                      <div className="space-y-2 animate-fadeIn">
                        <div className="flex gap-1.5 items-start">
                          <div className="w-6 h-6 rounded-md overflow-hidden bg-slate-100 text-[#0050cb] flex items-center justify-center text-[8px] font-extrabold border border-indigo-50 shrink-0">
                            GP
                          </div>
                          <div className="space-y-1 flex-grow min-w-0">
                            <span className="font-extrabold text-[#0050cb] text-[9px]">主理人 敏敏</span>
                            <p className="text-slate-700 text-[9px] leading-relaxed whitespace-pre-wrap truncate-4-lines">{platformContents.pyq.text}</p>
                            
                            <div className="relative w-16 aspect-square rounded-lg overflow-hidden border border-slate-200 mt-1">
                              <img 
                                alt="Pyq view" 
                                src={platformContents.pyq.img} 
                                className={`w-full h-full object-cover transition-all ${getFilterCSS()}`} 
                                referrerPolicy="no-referrer" 
                              />
                            </div>
                            <span className="text-[7px] text-slate-400 block mt-1">1分钟前</span>
                          </div>
                        </div>
                      </div>
                    )}

                  </div>

                  {/* Simulated interaction counts */}
                  <div className="p-1.5 border-t border-slate-100 bg-slate-50/80 backdrop-blur-xs flex justify-between items-center text-slate-400 text-[8px] shrink-0 px-3">
                    <div className="flex items-center gap-0.5">
                      <Heart size={10} className="text-rose-500 fill-rose-500" />
                      <span>182</span>
                    </div>
                    <div className="flex items-center gap-0.5">
                      <MessageCircle size={10} />
                      <span>24</span>
                    </div>
                    <div className="flex items-center gap-0.5">
                      <Bookmark size={10} />
                      <span>45</span>
                    </div>
                    <Share2 size={10} />
                  </div>

                </div>
              </div>

              {/* KPI Prediction widget */}
              <div className="bg-[#0050cb]/5 border border-[#0050cb]/10 p-3 rounded-2xl flex justify-between items-center">
                <div className="flex items-center gap-1.5 text-xs font-bold text-slate-700">
                  <TrendingUp size={13} className="text-[#0050cb]" />
                  <span>渠道爆款因子评估</span>
                </div>
                <div className="flex gap-3">
                  <div className="text-right">
                    <span className="text-[8px] text-slate-400 block font-bold leading-none">预估流量</span>
                    <span className="text-xs font-extrabold text-[#0050cb]">{platformContents[activePlatform].views}</span>
                  </div>
                  <div className="w-px h-5 bg-slate-200"></div>
                  <div className="text-right">
                    <span className="text-[8px] text-slate-400 block font-bold leading-none">预估转化</span>
                    <span className="text-xs font-extrabold text-[#0050cb]">{platformContents[activePlatform].ctr}</span>
                  </div>
                </div>
              </div>
            </div>

            {/* Quick Media Controls Panel inside Column 3 */}
            <div className="pt-4 border-t border-slate-150 space-y-3.5">
              <div className="flex justify-between items-center text-xs font-extrabold text-slate-600">
                <span className="flex items-center gap-1">
                  <Sliders size={13} className="text-[#0050cb]" />
                  多媒体画布滤镜与防盗
                </span>
                <span className="text-[9px] text-slate-400 font-bold bg-slate-50 border border-slate-200 px-1.5 py-0.5 rounded">GP 智能媒介</span>
              </div>

              {/* 1. Cropping or video trimming selector depending on selected activePlatform */}
              {!(activePlatform === 'dy' || activePlatform === 'sph') ? (
                <div className="space-y-1">
                  <span className="text-[9px] font-bold text-slate-400 block">构图比例画布裁剪:</span>
                  <div className="grid grid-cols-4 gap-1 text-[9px] font-bold">
                    {[
                      { id: 'original', label: '原图' },
                      { id: '1:1', label: '1:1 正方' },
                      { id: '3:4', label: '3:4 竖屏' },
                      { id: '16:9', label: '16:9 横屏' }
                    ].map((crop) => (
                      <button
                        key={crop.id}
                        onClick={() => { setMediaCrop(crop.id as any); showToast(`已设定比例为 ${crop.label}`); }}
                        className={`py-1 border rounded-md transition-all text-center cursor-pointer ${
                          mediaCrop === crop.id 
                            ? 'bg-[#0050cb]/5 border-[#0050cb] text-[#0050cb]' 
                            : 'bg-slate-50 border-slate-200 text-slate-500 hover:bg-slate-100'
                        }`}
                      >
                        {crop.label}
                      </button>
                    ))}
                  </div>
                </div>
              ) : (
                <div className="space-y-1">
                  <div className="flex justify-between text-[9px] font-bold text-slate-400">
                    <span>视频长度裁切点:</span>
                    <span className="text-[#0050cb] font-bold">{videoTrimStart}s - {videoTrimEnd}s</span>
                  </div>
                  <div className="relative h-3 bg-slate-100 rounded-full overflow-hidden flex items-center">
                    <div className="absolute inset-0 bg-gradient-to-r from-teal-200 to-indigo-100 opacity-60"></div>
                    <div className="absolute top-0 bottom-0 bg-[#0050cb]/25 border-l border-r border-[#0050cb]" style={{ left: `${videoTrimStart}%`, right: `${100 - videoTrimEnd}%` }}></div>
                  </div>
                  <div className="flex gap-1.5 text-[8px] font-bold">
                    <button 
                      onClick={() => { setVideoTrimStart(Math.max(0, videoTrimStart - 5)); }} 
                      className="flex-1 py-0.5 bg-slate-50 border border-slate-200 rounded text-slate-500 text-center cursor-pointer"
                    >
                      起点 -5%
                    </button>
                    <button 
                      onClick={() => { setVideoTrimEnd(Math.min(100, videoTrimEnd + 5)); }} 
                      className="flex-1 py-0.5 bg-slate-50 border border-slate-200 rounded text-slate-500 text-center cursor-pointer"
                    >
                      终点 +5%
                    </button>
                  </div>
                </div>
              )}

              {/* 2. Color Filter */}
              <div className="space-y-1">
                <span className="text-[9px] font-bold text-slate-400 block">应用色调滤镜:</span>
                <div className="grid grid-cols-5 gap-1 text-[8px] font-extrabold">
                  {[
                    { id: 'none', label: '原图' },
                    { id: 'cool', label: '冷通勤' },
                    { id: 'warm', label: '金缎' },
                    { id: 'vintage', label: '老钱' },
                    { id: 'high-contrast', label: '高反差' }
                  ].map((fItem) => (
                    <button
                      key={fItem.id}
                      onClick={() => { setMediaFilter(fItem.id as any); showToast(`色谱滤镜应用成功: ${fItem.label}`); }}
                      className={`py-1 border rounded transition-all text-center cursor-pointer ${
                        mediaFilter === fItem.id 
                          ? 'bg-[#0050cb] border-[#0050cb] text-white' 
                          : 'bg-slate-50 border-slate-200 text-slate-500 hover:bg-slate-100'
                      }`}
                    >
                      {fItem.label}
                    </button>
                  ))}
                </div>
              </div>

              {/* 3. Watermark */}
              <div className="space-y-1">
                <span className="text-[9px] font-bold text-slate-400 block">防盗图/商用水印 (Watermark):</span>
                <input 
                  type="text" 
                  value={watermark}
                  onChange={(e) => setWatermark(e.target.value)}
                  placeholder="贴入防伪水印 (如: GP自营重磅真丝)"
                  className="w-full text-[10px] px-2.5 py-1.5 bg-slate-50 border border-slate-200 rounded-lg outline-none focus:border-[#0050cb] text-slate-700"
                />
              </div>
            </div>

          </section>

        </div>
      </main>

      {/* 1. HIGH-FIDELITY IMPORT BUBBLE MODAL (POPUP STYLE) */}
      <AnimatePresence>
        {showImportModal && (
          <div id="import-modal-overlay" className="fixed inset-0 bg-[#090b11]/50 backdrop-blur-xs z-50 flex items-center justify-center p-4">
            <motion.div 
              initial={{ opacity: 0, scale: 0.95, y: 15 }}
              animate={{ opacity: 1, scale: 1, y: 0 }}
              exit={{ opacity: 0, scale: 0.95, y: 15 }}
              transition={{ duration: 0.25, ease: 'easeOut' }}
              className="bg-white rounded-[28px] max-w-lg w-full overflow-hidden border border-slate-200 shadow-2xl p-6.5 space-y-5"
            >
              {/* Modal Header */}
              <div className="flex justify-between items-start border-b border-slate-100 pb-3">
                <div className="space-y-1">
                  <h3 className="font-extrabold text-sm text-slate-900 flex items-center gap-1.5">
                    <UploadCloud size={16} className="text-[#0050cb]" />
                    导入产品源素材
                  </h3>
                  <p className="text-[10px] text-slate-400 font-semibold">请上传产品研发大纲、实拍配图，以便 AI 提炼各渠道分发脚本</p>
                </div>
                <button 
                  onClick={() => {
                    setIsGenerating(false);
                    setActiveExtractStep(null);
                    setShowImportModal(false);
                  }}
                  className="p-1 hover:bg-slate-100 text-slate-400 hover:text-slate-700 rounded-lg transition-colors cursor-pointer"
                >
                  <X size={15} />
                </button>
              </div>

              {/* Select import sources tabs inside modal */}
              <div className="flex bg-slate-100 p-0.5 rounded-xl border border-slate-150 shrink-0">
                <button
                  onClick={() => setSelectedImportType('preset')}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all text-center cursor-pointer ${
                    selectedImportType === 'preset' ? 'bg-white text-[#0050cb] shadow-xs' : 'text-slate-500'
                  }`}
                >
                  ✨ 预设爆款示例导入
                </button>
                <button
                  onClick={() => setSelectedImportType('docx')}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all text-center cursor-pointer ${
                    selectedImportType === 'docx' ? 'bg-white text-[#0050cb] shadow-xs' : 'text-slate-500'
                  }`}
                >
                  📂 本地文档与视频
                </button>
                <button
                  onClick={() => setSelectedImportType('url')}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all text-center cursor-pointer ${
                    selectedImportType === 'url' ? 'bg-white text-[#0050cb] shadow-xs' : 'text-slate-500'
                  }`}
                >
                  🔗 外部链接导入
                </button>
              </div>

              {/* Tab Contents */}
              <div className="space-y-4">
                
                {/* A. PRESET MODE (Ultra quick loading) */}
                {selectedImportType === 'preset' && (
                  <div className="space-y-3.5 animate-fadeIn">
                    <p className="text-xs text-slate-500 leading-normal">
                      我们为您提供了一组行业标杆级配方企划书（100%桑蚕丝免烫通勤衬衫系列），包含完整的研发参数、核心受众喜好以及实拍高清媒体。推荐新用户首选试用：
                    </p>
                    
                    <div className="p-3.5 rounded-2xl border border-[#0050cb]/15 bg-[#0050cb]/5 flex items-center justify-between gap-3">
                      <div className="space-y-0.5">
                        <span className="text-[10px] bg-indigo-50 border border-indigo-100 text-[#0050cb] px-2 py-0.5 rounded font-extrabold uppercase">RECOMMENDED</span>
                        <h4 className="text-xs font-bold text-slate-800">重磅免烫桑蚕丝早春企划.zip</h4>
                        <p className="text-[10px] text-slate-400">抗皱专利、大忙人刚需、一整套视觉底图</p>
                      </div>
                      <button 
                        onClick={handleLoadPresetTemplate}
                        className="px-3.5 py-1.5 bg-[#0050cb] hover:bg-[#0040a3] text-white text-xs font-bold rounded-xl transition-all shadow-xs cursor-pointer"
                      >
                        立即自动载入
                      </button>
                    </div>

                    {rawInput && (
                      <div className="p-2.5 bg-slate-50 rounded-xl border border-slate-150 text-[10px] text-slate-600 font-semibold max-h-[80px] overflow-y-auto leading-relaxed">
                        已载入: “{rawInput}”
                      </div>
                    )}
                  </div>
                )}

                {/* B. DOCX MODE (Local file drag & upload) */}
                {selectedImportType === 'docx' && (
                  <div className="space-y-4 animate-fadeIn">
                    <div
                      onDragOver={handleDragOver}
                      onDragLeave={handleDragLeave}
                      onDrop={handleDrop}
                      onClick={() => fileInputRef.current?.click()}
                      className={`border-2 border-dashed rounded-2xl p-6 text-center cursor-pointer transition-all flex flex-col items-center justify-center space-y-2 ${
                        isDragging 
                          ? 'border-[#0050cb] bg-[#0050cb]/5 scale-[0.99]' 
                          : 'border-slate-200 bg-slate-50 hover:bg-slate-100/50'
                      }`}
                    >
                      <input 
                        type="file" 
                        ref={fileInputRef} 
                        onChange={handleFileSelect} 
                        multiple 
                        className="hidden" 
                      />
                      <UploadCloud size={28} className={`text-slate-400 ${isDragging ? 'animate-bounce text-[#0050cb]' : ''}`} />
                      <p className="text-xs font-bold text-slate-700">将文档拖到此处，或 <span className="text-[#0050cb]">点击上传</span></p>
                      <p className="text-[10px] text-slate-400 font-semibold">支持 DOCX, PDF, Excel, PNG, JPG, MP4 视频大纲文件</p>
                    </div>

                    {/* Show files loaded */}
                    {attachedFiles.length > 0 && (
                      <div className="space-y-1.5 max-h-[100px] overflow-y-auto bg-slate-50 p-2.5 rounded-xl border border-slate-200/50">
                        <span className="text-[9px] font-bold text-slate-400 uppercase">已载入素材：</span>
                        <div className="grid grid-cols-2 gap-1.5">
                          {attachedFiles.map((f) => (
                            <div key={f.id} className="p-1.5 bg-white rounded-lg border border-slate-150 flex items-center justify-between gap-1.5 text-[9px] font-semibold text-slate-600">
                              <span className="truncate flex-1">{f.name}</span>
                              <button onClick={() => removeFile(f.id)} className="text-rose-500 hover:text-rose-700">✕</button>
                            </div>
                          ))}
                        </div>
                      </div>
                    )}
                  </div>
                )}

                {/* C. URL MODE */}
                {selectedImportType === 'url' && (
                  <div className="space-y-3 animate-fadeIn">
                    <span className="text-xs font-bold text-slate-600 block">输入外部产品企划或竞品详情 URL 链接</span>
                    <input 
                      type="url"
                      value={importUrl}
                      onChange={(e) => setImportUrl(e.target.value)}
                      placeholder="https://example.com/product-specs-page"
                      className="w-full text-xs px-3 py-2.5 bg-slate-50 border border-slate-200 focus:border-[#0050cb] rounded-xl outline-none"
                    />
                    <p className="text-[10px] text-slate-400 leading-normal font-semibold">
                      GrowthPulse AI 将自动模拟爬网解析该网页中所有的结构化参数、面料科技、配图并自动换能。
                    </p>
                  </div>
                )}

                {/* Description outline textarea input (Visible in all tabs as a backup summary) */}
                <div className="space-y-1.5">
                  <label className="text-xs font-bold text-slate-600 block">补充说明大纲或产品促销简写 (可选)</label>
                  <textarea 
                    rows={2}
                    value={rawInput}
                    onChange={(e) => setRawInput(e.target.value)}
                    placeholder="在这里贴入您的草稿描述，AI 将基于大纲智能调配"
                    className="w-full bg-slate-50 focus:bg-white text-xs px-3 py-2 rounded-xl border border-slate-200 focus:border-[#0050cb] outline-none font-medium resize-none leading-relaxed"
                  />
                </div>

                {/* AI progress tracker inside Modal */}
                <AnimatePresence>
                  {isGenerating && activeExtractStep !== null && (
                    <motion.div 
                      initial={{ opacity: 0, y: 5 }}
                      animate={{ opacity: 1, y: 0 }}
                      exit={{ opacity: 0 }}
                      className="bg-[#0050cb]/5 p-3 rounded-2xl border border-[#0050cb]/10 space-y-2 text-[10px]"
                    >
                      <div className="flex items-center gap-1.5 font-bold text-slate-700">
                        <RefreshCw className="animate-spin text-[#0050cb]" size={11} />
                        <span>GrowthPulse AI 全链路提取中...</span>
                      </div>
                      <div className="space-y-1 text-slate-500 font-semibold">
                        <div className={`flex items-center gap-1.5 ${activeExtractStep >= 0 ? 'text-[#0050cb] font-extrabold' : ''}`}>
                          <span>{activeExtractStep > 0 ? '✓' : '●'}</span>
                          <span>解析多媒体素材、文字参数及防皱视频指纹</span>
                        </div>
                        <div className={`flex items-center gap-1.5 ${activeExtractStep >= 1 ? 'text-[#0050cb] font-extrabold' : ''}`}>
                          <span>{activeExtractStep > 1 ? '✓' : '●'}</span>
                          <span>交叉比对 25-35 岁白领群体消费情感偏向</span>
                        </div>
                        <div className={`flex items-center gap-1.5 ${activeExtractStep >= 2 ? 'text-[#0050cb] font-extrabold' : ''}`}>
                          <span>{activeExtractStep > 2 ? '✓' : '●'}</span>
                          <span>捕获该行业当季流量前 10% 的高转化 Hook 钩子</span>
                        </div>
                        <div className={`flex items-center gap-1.5 ${activeExtractStep >= 3 ? 'text-[#0050cb] font-extrabold' : ''}`}>
                          <span>{activeExtractStep > 3 ? '✓' : '●'}</span>
                          <span>基于五大社交媒介推荐算法，矩阵分发精绘重塑中</span>
                        </div>
                      </div>
                    </motion.div>
                  )}
                </AnimatePresence>

              </div>

              {/* Modal Actions */}
              <div className="flex gap-2 justify-end border-t border-slate-100 pt-4">
                <button
                  type="button"
                  onClick={() => setShowImportModal(false)}
                  className="px-4 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs rounded-xl transition-all cursor-pointer"
                >
                  取消
                </button>
                <button
                  type="button"
                  onClick={handleAIExtractAndGenerate}
                  disabled={isGenerating}
                  className="px-4 py-2 bg-[#0050cb] hover:bg-[#0040a3] disabled:opacity-50 text-white font-extrabold text-xs rounded-xl transition-all shadow-md cursor-pointer flex items-center gap-1"
                >
                  {isGenerating ? '提炼大纲中...' : '立即提取大纲并生成方案'}
                </button>
              </div>
            </motion.div>
          </div>
        )}
      </AnimatePresence>

      {/* 2. HIGH-FIDELITY EXPORT BUBBLE MODAL (MATCHES SCREENSHOT SPEC) */}
      <AnimatePresence>
        {showExportModal && (
          <div id="export-modal-overlay" className="fixed inset-0 bg-[#090b11]/50 backdrop-blur-xs z-50 flex items-center justify-center p-4">
            <motion.div 
              initial={{ opacity: 0, scale: 0.95, y: 15 }}
              animate={{ opacity: 1, scale: 1, y: 0 }}
              exit={{ opacity: 0, scale: 0.95, y: 15 }}
              transition={{ duration: 0.25, ease: 'easeOut' }}
              className="bg-white rounded-[32px] max-w-sm w-full overflow-hidden border border-slate-200 shadow-2xl p-7 flex flex-col justify-between"
            >
              {/* Header */}
              <div className="flex justify-between items-center shrink-0">
                <span className="font-extrabold text-slate-900 text-sm">导出</span>
                <button 
                  onClick={() => setShowExportModal(false)}
                  className="p-1 hover:bg-slate-100 text-slate-400 hover:text-slate-700 rounded-full transition-colors cursor-pointer"
                >
                  <X size={16} />
                </button>
              </div>

              {/* Body */}
              <div className="space-y-5 mt-4 flex-grow">
                
                <div>
                  <span className="text-[10px] font-bold text-slate-400 uppercase block tracking-wider mb-2">Format</span>
                  
                  {/* Selection List */}
                  <div className="space-y-3">
                    
                    {/* Option 1: Canva */}
                    <div 
                      onClick={() => !isExporting && setSelectedExportFormat('canva')}
                      className={`p-3.5 rounded-2xl border-2 transition-all cursor-pointer flex items-center justify-between ${
                        selectedExportFormat === 'canva' 
                          ? 'border-[#0050cb] bg-[#0050cb]/5' 
                          : 'border-slate-100 bg-slate-50/50 hover:bg-slate-50'
                      }`}
                    >
                      <div className="flex items-center gap-3">
                        {/* Custom visual radio matching screenshot */}
                        <div className={`w-5 h-5 rounded-full border-2 flex items-center justify-center ${
                          selectedExportFormat === 'canva' ? 'border-[#0050cb]' : 'border-slate-300'
                        }`}>
                          {selectedExportFormat === 'canva' && (
                            <div className="w-2.5 h-2.5 rounded-full bg-[#0050cb]" />
                          )}
                        </div>
                        <div>
                          <span className="font-extrabold text-xs text-slate-800 block">Canva 协同画布</span>
                          <span className="text-[9px] text-slate-400 block mt-0.5">打包高清媒体并同步视觉图层</span>
                        </div>
                      </div>
                      <span className="text-[9px] bg-indigo-50 text-[#0050cb] border border-indigo-100 px-1.5 py-0.5 rounded-md font-bold shrink-0">推荐</span>
                    </div>

                    {/* Option 2: Jianying */}
                    <div 
                      onClick={() => !isExporting && setSelectedExportFormat('jianying')}
                      className={`p-3.5 rounded-2xl border-2 transition-all cursor-pointer flex items-center justify-between ${
                        selectedExportFormat === 'jianying' 
                          ? 'border-[#0050cb] bg-[#0050cb]/5' 
                          : 'border-slate-100 bg-slate-50/50 hover:bg-slate-50'
                      }`}
                    >
                      <div className="flex items-center gap-3">
                        <div className={`w-5 h-5 rounded-full border-2 flex items-center justify-center ${
                          selectedExportFormat === 'jianying' ? 'border-[#0050cb]' : 'border-slate-300'
                        }`}>
                          {selectedExportFormat === 'jianying' && (
                            <div className="w-2.5 h-2.5 rounded-full bg-[#0050cb]" />
                          )}
                        </div>
                        <div>
                          <span className="font-extrabold text-xs text-slate-800 block">剪映/CapCut 轨包</span>
                          <span className="text-[9px] text-slate-400 block mt-0.5">多轨语音口播与双语字幕同步</span>
                        </div>
                      </div>
                      <span className="text-[9px] bg-slate-100 text-slate-500 px-1.5 py-0.5 rounded-md font-bold shrink-0">专业</span>
                    </div>

                    {/* Option 3: ZIP Download */}
                    <div 
                      onClick={() => !isExporting && setSelectedExportFormat('download')}
                      className={`p-3.5 rounded-2xl border-2 transition-all cursor-pointer flex items-center justify-between ${
                        selectedExportFormat === 'download' 
                          ? 'border-[#0050cb] bg-[#0050cb]/5' 
                          : 'border-slate-100 bg-slate-50/50 hover:bg-slate-50'
                      }`}
                    >
                      <div className="flex items-center gap-3">
                        <div className={`w-5 h-5 rounded-full border-2 flex items-center justify-center ${
                          selectedExportFormat === 'download' ? 'border-[#0050cb]' : 'border-slate-300'
                        }`}>
                          {selectedExportFormat === 'download' && (
                            <div className="w-2.5 h-2.5 rounded-full bg-[#0050cb]" />
                          )}
                        </div>
                        <div>
                          <span className="font-extrabold text-xs text-slate-800 block">本地离线素材打包</span>
                          <span className="text-[9px] text-slate-400 block mt-0.5">高清配图 + TXT脚本离线备份</span>
                        </div>
                      </div>
                      <span className="text-[9px] bg-slate-100 text-slate-500 px-1.5 py-0.5 rounded-md font-bold shrink-0">离线</span>
                    </div>

                  </div>
                </div>

                {/* Subtle Divider */}
                <div className="h-px bg-slate-100 w-full my-4" />

                {/* Terms and compliance statement matching screenshot */}
                <p className="text-[10px] text-slate-400 leading-normal font-semibold">
                  您即将把 Stitch 数据打包导出到外部设计终端。导出完成后，您的内容将受相应平台的
                  <span className="text-[#0050cb] underline font-bold cursor-pointer">《服务隐私协议》</span>和
                  <span className="text-[#0050cb] underline font-bold cursor-pointer">《生成式 AI 使用限制政策》</span>的约束。
                </p>

                {/* Internal progress bar if active */}
                {isExporting && (
                  <div className="space-y-1.5 bg-slate-50 p-3 rounded-2xl border border-slate-150 text-[10px]">
                    <div className="flex justify-between font-bold text-slate-600">
                      <span>Stitch 协同数据传输中...</span>
                      <span className="text-[#0050cb]">{exportProgress}%</span>
                    </div>
                    <div className="h-1 bg-slate-200 rounded-full overflow-hidden">
                      <div className="h-full bg-[#0050cb] transition-all duration-300" style={{ width: `${exportProgress}%` }} />
                    </div>
                    <span className="text-[9px] text-slate-400 font-semibold block">{exportStatusText}</span>
                  </div>
                )}

              </div>

              {/* Bottom Big Confirmation Action Button */}
              <div className="mt-5 shrink-0">
                <button
                  onClick={handleConfirmExport}
                  disabled={isExporting}
                  className="w-full py-3 bg-[#0f172a] hover:bg-[#1e293b] active:scale-[0.98] disabled:opacity-50 text-white font-extrabold text-xs rounded-full transition-all tracking-wide shadow-sm"
                >
                  {isExporting ? '数据无损压包中...' : (
                    selectedExportFormat === 'canva' ? '一键注入 Canva 画布' : 
                    selectedExportFormat === 'jianying' ? '同步至本地剪映工程' : 
                    '打包高清离线配图下载'
                  )}
                </button>
              </div>
            </motion.div>
          </div>
        )}
      </AnimatePresence>

    </div>
  );
}
```

