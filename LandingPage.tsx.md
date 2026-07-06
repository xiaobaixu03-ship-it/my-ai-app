# LandingPage\.tsx

```TypeScript
import { motion } from 'motion/react';
import { 
  Play, 
  CheckCircle2, 
  TrendingUp, 
  Sparkles, 
  Bot, 
  Activity, 
  ArrowRight, 
  Zap, 
  BarChart3, 
  FileSearch, 
  MessageSquare, 
  UserCheck, 
  ShieldCheck, 
  Clock, 
  Layers, 
  Workflow, 
  Target, 
  Users, 
  Calculator,
  Search,
  Check
} from 'lucide-react';
import { PageId } from '../types';

interface LandingPageProps {
  onNavigate: (page: PageId) => void;
  canGoBack: boolean;
  onGoBack: () => void;
}

export default function LandingPage({ onNavigate, canGoBack, onGoBack }: LandingPageProps) {
  const capabilityMatrix = [
    { title: '策略问诊', desc: '对话形式进行AI问诊，定位客源、内容、转化、合规等增长短板。', icon: MessageSquare },
    { title: '账号体检', desc: '提供多平台账号及内容，扫描内容健康度与增长潜力。', icon: ShieldCheck },
    { title: '策略生成', desc: '自动生成30/90天增长路线，明确每周核心目标与实操动作。', icon: Workflow },
    { title: '竞品雷达', desc: '智能监控相关竞品，提炼高点击、高转化的关键词和爆款内容。', icon: Search },
    { title: '痛点挖掘', desc: '语义分析用户反馈、评论，自动生成用户需求与痛点洞察报告。', icon: FileSearch },
    { title: '热点嫁接', desc: '智能匹配行业即时热点与产品卖点，快速生成无缝借势内容角度。', icon: Zap },
    { title: '内容工坊', desc: '输入核心卖点或观点，自动生成多平台差异化内容矩阵及脚本。', icon: Layers },
    { title: '获客引擎', desc: '输出非投流自然流获客SOP，提供合规、高转化私域引流方案。', icon: Target },
    { title: 'AI 陪跑', desc: '每日推送具体可落地动作，7×24小时在线随时解答实操疑问。', icon: Bot },
    { title: '线索归因', desc: '打通全链路曝光与成交数据，看清并优化真实客户转化来源。', icon: Users },
    { title: 'ROI 核算', desc: '自动核算各平台单客成本与总产出，智能建议调整低效渠道。', icon: Calculator },
    { title: '策略迭代', desc: '基于每周真实转化数据，自动生成下周工作重点与资源分配建议。', icon: Activity },
  ];

  return (
    <div id="landing-page-root" className="bg-[#faf8ff] text-[#191b24] min-h-screen font-sans selection:bg-[#0050cb]/20 overflow-x-hidden">
      {/* TopNavBar */}
      <header id="landing-header" className="sticky top-0 w-full z-50 bg-white/80 backdrop-blur-xl border-b border-[#c2c6d8]/30 shadow-sm transition-all duration-300">
        <div className="flex justify-between items-center h-16 max-w-7xl mx-auto px-6 md:px-12">
          <div className="flex items-center gap-2">
            <span className="font-sans text-2xl font-bold tracking-tight text-[#191b24]">
              <span className="text-[#0050cb]">Growth</span>Pulse
            </span>
          </div>
          <nav className="hidden md:flex items-center gap-8">
            <a className="text-[#0050cb] font-semibold border-b-2 border-[#0050cb] pb-1 transition-all duration-300 cursor-pointer">
              首页
            </a>
            <a 
              onClick={() => onNavigate('playbook')} 
              className="text-[#424656] hover:text-[#0050cb] transition-all duration-300 cursor-pointer"
            >
              产品介绍
            </a>
            <a 
              onClick={() => onNavigate('playbook')} 
              className="text-[#424656] hover:text-[#0050cb] transition-all duration-300 cursor-pointer"
            >
              行业解决方案
            </a>
            <a className="text-[#424656] hover:text-[#0050cb] transition-all duration-300 cursor-pointer">
              客户案例
            </a>
          </nav>
          <div className="flex items-center gap-4">
            <button className="px-5 py-2 font-medium text-[#424656] hover:text-[#191b24] transition-colors">
              登录
            </button>
            <button 
              onClick={() => onNavigate('dashboard')} 
              className="px-6 py-2.5 bg-[#0050cb] text-white font-semibold rounded-full hover:bg-[#003fa4] transition-all shadow-md hover:shadow-lg active:scale-95"
            >
              我的工作台
            </button>
          </div>
        </div>
      </header>

      {/* Hero Section */}
      <section id="hero-section" className="text-center overflow-hidden pb-12 pt-24 md:pt-32 px-6">
        <div className="max-w-4xl mx-auto">
          <motion.div 
            initial={{ opacity: 0, y: 15 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.6 }}
            className="inline-flex items-center gap-2 px-4 py-1.5 bg-[#ecedfa] rounded-full text-[#0050cb] font-medium text-xs md:text-sm mb-8"
          >
            <span className="relative flex h-2.5 w-2.5">
              <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-[#0050cb] opacity-75"></span>
              <span className="relative inline-flex rounded-full h-2.5 w-2.5 bg-[#0050cb]"></span>
            </span>
            AI驱动的全自动营销时代已来
          </motion.div>
          
          <motion.h1 
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.7, delay: 0.1 }}
            className="text-4xl md:text-6xl font-extrabold mb-8 tracking-tight leading-tight text-[#191b24]"
          >
            让增长变得 <span className="text-[#0050cb] relative inline-block">简单可控</span>
          </motion.h1>
          
          <motion.p 
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.7, delay: 0.2 }}
            className="text-[#424656] text-base md:text-lg max-w-2xl mx-auto mb-12 leading-relaxed"
          >
            用AI打造您的专属增长团队，解决内容、获客、转化等核心难题。<br className="hidden md:block"/>
            GrowthPulse 为您提供从业务诊断到全平台执行的闭环增长服务。
          </motion.p>
          
          <motion.div 
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ duration: 0.5, delay: 0.3 }}
            className="flex flex-col sm:flex-row justify-center gap-4"
          >
            <button 
              onClick={() => onNavigate('diagnosis')}
              className="px-10 py-4.5 bg-[#0050cb] text-white font-bold text-base md:text-lg rounded-full shadow-lg hover:bg-[#003fa4] hover:shadow-xl transition-all hover:scale-[1.02] active:scale-95"
            >
              免费进行业务诊断
            </button>
          </motion.div>
        </div>
      </section>

      {/* Video/Image Showcase Section */}
      <section id="showcase-section" className="py-12 px-6">
        <div className="max-w-5xl mx-auto">
          <div className="relative aspect-video rounded-3xl overflow-hidden shadow-2xl border border-[#c2c6d8]/40 group cursor-pointer bg-[#e1e2ee]">
            <img 
              alt="GrowthPulse Video Cover" 
              className="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" 
              src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=1200&q=80"
              referrerPolicy="no-referrer"
            />
            <div className="absolute inset-0 bg-black/40 flex flex-col justify-end p-8 md:p-12 bg-gradient-to-t from-black/80 via-black/20 to-transparent">
              <p className="text-white font-semibold text-lg md:text-xl max-w-xl leading-relaxed mb-4">
                了解GrowthPulse，探索AI如何重塑您的业务增长曲线
              </p>
              <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-20 h-20 bg-white/90 backdrop-blur text-[#0050cb] rounded-full flex items-center justify-center shadow-2xl group-hover:scale-110 transition-transform duration-300">
                <Play size={36} className="fill-[#0050cb] translate-x-0.5" />
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Features Grid */}
      <section id="features-section" className="py-16 px-6 bg-white/50 border-y border-[#ecedfa]">
        <div className="max-w-7xl mx-auto">
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
            <div className="p-8 bg-white rounded-3xl border border-[#ecedfa] shadow-sm hover:border-[#0050cb]/30 hover:shadow-md transition-all">
              <div className="w-12 h-12 bg-[#ecedfa] text-[#0050cb] rounded-2xl flex items-center justify-center mb-6">
                <Bot size={24} />
              </div>
              <h3 className="text-xl font-bold mb-1">业务诊断</h3>
              <span className="text-xs font-semibold text-[#0050cb]/70 uppercase tracking-wider block mb-4">Diagnosis</span>
              <p className="text-[#424656] text-sm leading-relaxed">自动化全域数据扫描，精准定位业务增长瓶颈</p>
            </div>
            <div className="p-8 bg-white rounded-3xl border border-[#ecedfa] shadow-sm hover:border-[#0050cb]/30 hover:shadow-md transition-all">
              <div className="w-12 h-12 bg-[#ecedfa] text-[#0050cb] rounded-2xl flex items-center justify-center mb-6">
                <FileSearch size={24} />
              </div>
              <h3 className="text-xl font-bold mb-1">行情洞察</h3>
              <span className="text-xs font-semibold text-[#0050cb]/70 uppercase tracking-wider block mb-4">Intelligence</span>
              <p className="text-[#424656] text-sm leading-relaxed">实时捕获市场商机，智能拆机分析差异化竞争点</p>
            </div>
            <div className="p-8 bg-white rounded-3xl border border-[#ecedfa] shadow-sm hover:border-[#0050cb]/30 hover:shadow-md transition-all">
              <div className="w-12 h-12 bg-[#ecedfa] text-[#0050cb] rounded-2xl flex items-center justify-center mb-6">
                <Zap size={24} />
              </div>
              <h3 className="text-xl font-bold mb-1">自动执行</h3>
              <span className="text-xs font-semibold text-[#0050cb]/70 uppercase tracking-wider block mb-4">Execution</span>
              <p className="text-[#424656] text-sm leading-relaxed">营销内容智能生成，多平台策略一键同步</p>
            </div>
            <div className="p-8 bg-white rounded-3xl border border-[#ecedfa] shadow-sm hover:border-[#0050cb]/30 hover:shadow-md transition-all">
              <div className="w-12 h-12 bg-[#ecedfa] text-[#0050cb] rounded-2xl flex items-center justify-center mb-6">
                <TrendingUp size={24} />
              </div>
              <h3 className="text-xl font-bold mb-1">回报复盘</h3>
              <span className="text-xs font-semibold text-[#0050cb]/70 uppercase tracking-wider block mb-4">ROI</span>
              <p className="text-[#424656] text-sm leading-relaxed">效果及时追踪回溯，让每一份投入都看得见</p>
            </div>
          </div>
        </div>
      </section>

      {/* Personas Section */}
      <section id="personas-section" className="py-24 px-6 bg-[#ecedfa]/30">
        <div className="max-w-7xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-3xl md:text-4xl font-extrabold text-[#191b24] mb-4">
              不管你处在哪个阶段，我们都在这
            </h2>
            <p className="text-[#424656] max-w-xl mx-auto">针对不同发展时期的业务定制，智能规划专属增长路径</p>
          </div>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {/* Persona 1 */}
            <div className="bg-white p-10 rounded-3xl border border-[#ecedfa] shadow-sm hover:shadow-md transition-all flex flex-col h-full">
              <div className="text-4xl mb-6">🤔</div>
              <h3 className="text-2xl font-bold text-[#191b24] mb-4">迷茫新手</h3>
              <p className="text-[#424656] text-sm mb-8 leading-relaxed flex-grow">
                "我有自己的店铺/产品，但不懂运营，不知道什么营销方式对我的业务真正有效"
              </p>
              <div className="space-y-4 pt-6 border-t border-[#ecedfa]">
                <p className="font-bold text-[#0050cb] text-sm">专属支持：</p>
                <ul className="space-y-3">
                  <li className="flex items-start gap-2.5 text-[#424656]">
                    <CheckCircle2 size={18} className="text-[#0050cb] shrink-0 mt-0.5" />
                    <span className="text-sm">AI业务诊断与行情洞察，定位高效营销切入点</span>
                  </li>
                  <li className="flex items-start gap-2.5 text-[#424656]">
                    <CheckCircle2 size={18} className="text-[#0050cb] shrink-0 mt-0.5" />
                    <span className="text-sm">从0到1策略地图，明确每日具体落地实操动作</span>
                  </li>
                </ul>
              </div>
            </div>
            
            {/* Persona 2 */}
            <div className="bg-white p-10 rounded-3xl border-2 border-[#0050cb] shadow-lg relative flex flex-col h-full transform scale-[1.02]">
              <div className="absolute top-4 right-4 px-3 py-1 bg-[#0050cb] text-white text-[10px] font-bold rounded-full uppercase tracking-wider">
                Most Popular
              </div>
              <div className="text-4xl mb-6">📞</div>
              <h3 className="text-2xl font-bold text-[#191b24] mb-4">焦虑获客人</h3>
              <p className="text-[#424656] text-sm mb-8 leading-relaxed flex-grow">
                "已经尝试营销或投放，但成本高、效果不稳，急需懂行的人帮我调整策略、找到稳定获客渠道。"
              </p>
              <div className="space-y-4 pt-6 border-t border-[#ecedfa]">
                <p className="font-bold text-[#0050cb] text-sm">专属支持：</p>
                <ul className="space-y-3">
                  <li className="flex items-start gap-2.5 text-[#424656]">
                    <CheckCircle2 size={18} className="text-[#0050cb] shrink-0 mt-0.5" />
                    <span className="text-sm">全链路营销透视，精准发现获客流失瓶颈与原因</span>
                  </li>
                  <li className="flex items-start gap-2.5 text-[#424656]">
                    <CheckCircle2 size={18} className="text-[#0050cb] shrink-0 mt-0.5" />
                    <span className="text-sm">分析并A/B测试高效渠道，搭建稳定获客留存闭环</span>
                  </li>
                </ul>
              </div>
            </div>

            {/* Persona 3 */}
            <div className="bg-white p-10 rounded-3xl border border-[#ecedfa] shadow-sm hover:shadow-md transition-all flex flex-col h-full">
              <div className="text-4xl mb-6">⚙️</div>
              <h3 className="text-2xl font-bold text-[#191b24] mb-4">效率追求者</h3>
              <p className="text-[#424656] text-sm mb-8 leading-relaxed flex-grow">
                "我很清楚要做哪些渠道，但无法高效准备营销物料，需要AI辅助执行，释放精力做策略规划。"
              </p>
              <div className="space-y-4 pt-6 border-t border-[#ecedfa]">
                <p className="font-bold text-[#0050cb] text-sm">专属支持：</p>
                <ul className="space-y-3">
                  <li className="flex items-start gap-2.5 text-[#424656]">
                    <CheckCircle2 size={18} className="text-[#0050cb] shrink-0 mt-0.5" />
                    <span className="text-sm">AI工作流深度配合，高效生成内容矩阵与全域发布</span>
                  </li>
                  <li className="flex items-start gap-2.5 text-[#424656]">
                    <CheckCircle2 size={18} className="text-[#0050cb] shrink-0 mt-0.5" />
                    <span className="text-sm">数据多维汇总，智能分析表现，辅助进行调优迭代</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Core Capability Matrix */}
      <section id="capability-matrix-section" className="py-24 px-6 bg-white">
        <div className="max-w-7xl mx-auto">
          <div className="text-center mb-20">
            <h2 className="text-3xl md:text-4xl font-extrabold text-[#191b24] mb-4">
              核心能力矩阵
            </h2>
            <p className="text-[#424656] text-base md:text-lg max-w-xl mx-auto">
              打通增长全链路的十二大核心AI智能模块，赋能业务起飞
            </p>
          </div>
          <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-6">
            {capabilityMatrix.map((item, index) => {
              const IconComp = item.icon;
              return (
                <div 
                  key={index} 
                  className="bg-white p-8 rounded-3xl border border-[#ecedfa] hover:border-[#0050cb]/40 hover:shadow-lg hover:scale-[1.01] transition-all duration-300 flex flex-col group"
                >
                  <div className="w-12 h-12 bg-[#ecedfa]/70 text-[#0050cb] rounded-2xl flex items-center justify-center mb-6 group-hover:bg-[#0050cb] group-hover:text-white transition-all duration-300">
                    <IconComp size={22} />
                  </div>
                  <h3 className="text-lg font-bold mb-3">{item.title}</h3>
                  <p className="text-xs text-[#424656] leading-relaxed flex-grow">
                    {item.desc}
                  </p>
                </div>
              );
            })}
          </div>
        </div>
      </section>

      {/* Case Studies */}
      <section id="cases-section" className="py-24 px-6 bg-[#ecedfa]/30">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-3xl md:text-4xl font-extrabold text-[#191b24] text-center mb-20">
            赋能不同领域，见证可感知的成果
          </h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div className="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-md border border-[#ecedfa] group transition-all">
              <div className="h-48 overflow-hidden relative">
                <img 
                  alt="SOHO Case study image" 
                  className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" 
                  src="https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=800&q=80"
                  referrerPolicy="no-referrer"
                />
              </div>
              <div className="p-10">
                <span className="inline-block px-3 py-1 bg-[#ecedfa] text-[#0050cb] text-xs font-bold rounded-full mb-6">
                  外贸 SOHO
                </span>
                <div className="text-[#0050cb] font-extrabold text-5xl mb-2">320%</div>
                <div className="text-[#424656] text-xs font-semibold mb-6 uppercase tracking-wider">询盘增长率</div>
                <p className="text-[#424656] text-sm leading-relaxed">
                  通过精准痛点挖掘和全天候AI陪跑，在无须投流的情况下，极速拓展海外高意向客户资源。
                </p>
              </div>
            </div>

            <div className="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-md border border-[#ecedfa] group transition-all">
              <div className="h-48 overflow-hidden relative">
                <img 
                  alt="Local Life Case study image" 
                  className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" 
                  src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?auto=format&fit=crop&w=800&q=80"
                  referrerPolicy="no-referrer"
                />
              </div>
              <div className="p-10">
                <span className="inline-block px-3 py-1 bg-[#ecedfa] text-[#0050cb] text-xs font-bold rounded-full mb-6">
                  本地生活服务
                </span>
                <div className="text-[#0050cb] font-extrabold text-5xl mb-2">15W+</div>
                <div className="text-[#424656] text-xs font-semibold mb-6 uppercase tracking-wider">月均精准流量</div>
                <p className="text-[#424656] text-sm leading-relaxed">
                  "接入内容工坊后，到店转化率提升了50%以上，精准匹配了周边极具黏性的社区和年轻消费群体。"
                </p>
              </div>
            </div>

            <div className="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-md border border-[#ecedfa] group transition-all">
              <div className="h-48 overflow-hidden relative">
                <img 
                  alt="IP study image" 
                  className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" 
                  src="https://images.unsplash.com/photo-1488190211105-8b0e65b80b4e?auto=format&fit=crop&w=800&q=80"
                  referrerPolicy="no-referrer"
                />
              </div>
              <div className="p-10">
                <span className="inline-block px-3 py-1 bg-[#ecedfa] text-[#0050cb] text-xs font-bold rounded-full mb-6">
                  知识付费/IP
                </span>
                <div className="text-[#0050cb] font-extrabold text-5xl mb-2">80%</div>
                <div className="text-[#424656] text-xs font-semibold mb-6 uppercase tracking-wider">运营成本降低</div>
                <p className="text-[#424656] text-sm leading-relaxed">
                  "AI极速自动化脚本产出，代替了冗长的人力策划团队。根据行业热点自动微调，实现低投入、高爆粉。"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Bottom CTA Section */}
      <section id="cta-section" className="py-20 px-6">
        <div className="max-w-6xl mx-auto">
          <div className="rounded-[40px] p-12 md:p-20 text-center relative overflow-hidden bg-[#0050cb]">
            <div className="relative z-10 space-y-8 max-w-2xl mx-auto">
              <h2 className="text-3xl md:text-5xl text-white font-extrabold tracking-tight leading-tight">
                准备开启你的增长之旅了吗？
              </h2>
              <p className="text-white/80 text-sm md:text-base leading-relaxed">
                加入 5000+ 企业，正在使用 GrowthPulse 极速赋能营销，实现数字化自驱闭环增长。
              </p>
              <div className="flex flex-col sm:flex-row justify-center gap-4 pt-4">
                <button 
                  onClick={() => onNavigate('chat')}
                  className="px-8 py-4 bg-white text-[#0050cb] font-bold rounded-full hover:bg-neutral-100 shadow-xl transition-all hover:scale-105 active:scale-95"
                >
                  立即开始免费诊断
                </button>
                <button 
                  className="px-8 py-4 bg-transparent text-white border border-white/50 hover:bg-white/10 font-bold rounded-full transition-all active:scale-95"
                >
                  预约专家演示
                </button>
              </div>
            </div>
            {/* Soft decorative visual circle */}
            <div className="absolute -right-24 -bottom-24 w-80 h-80 bg-white/10 rounded-full blur-3xl pointer-events-none"></div>
            <div className="absolute -left-24 -top-24 w-80 h-80 bg-white/10 rounded-full blur-3xl pointer-events-none"></div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer id="landing-footer" className="w-full py-12 border-t border-[#ecedfa] bg-white text-[#424656]">
        <div className="max-w-7xl mx-auto px-6 md:px-12 flex flex-col md:flex-row justify-between items-center gap-8">
          <div className="flex items-center gap-4">
            <span className="font-sans text-2xl font-bold tracking-tight text-[#191b24]">
              <span className="text-[#0050cb]">Growth</span>Pulse
            </span>
            <span className="text-[#c2c6d8] text-sm hidden md:block">|</span>
            <p className="text-xs text-[#424656]/70">© 2026 GrowthPulse. All rights reserved.</p>
          </div>
          <div className="flex gap-6 text-sm font-medium text-[#424656]/80">
            <a className="hover:text-[#0050cb] transition-colors cursor-pointer">Privacy Policy</a>
            <a className="hover:text-[#0050cb] transition-colors cursor-pointer">Terms of Service</a>
            <a className="hover:text-[#0050cb] transition-colors cursor-pointer">Security</a>
            <a className="hover:text-[#0050cb] transition-colors cursor-pointer">Status</a>
          </div>
        </div>
      </footer>
    </div>
  );
}
```

