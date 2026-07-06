# AIDirectorChat\.tsx

```TypeScript
import { useState, useRef, useEffect } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { 
  ArrowLeft, 
  Home,
  Send, 
  Sparkles, 
  Plus, 
  Mic, 
  Zap, 
  ExternalLink,
  ChevronRight,
  Bot,
  User,
  Library,
  BookOpen
} from 'lucide-react';
import { PageId } from '../types';

interface Message {
  id: string;
  sender: 'ai' | 'user';
  text?: string;
  isActionCard?: boolean;
  cards?: Array<{
    title: string;
    type: string;
    desc: string;
  }>;
}

interface AIDirectorChatProps {
  onNavigate: (page: PageId) => void;
  onGoBack: () => void;
  onGoHome: () => void;
}

export default function AIDirectorChat({ onNavigate, onGoBack, onGoHome }: AIDirectorChatProps) {
  // Messages state
  const [messages, setMessages] = useState<Message[]>([
    {
      id: 'm1',
      sender: 'ai',
      text: '你好！作为你的 AI 增长总监，我已经深层析了你的背景：一位深耕**外贸女装的 SOHO 卖家**。针对你目前在**小红书的冷启动**阶段，我为你整体规划了第一周的执行路径与核心创意脉络：'
    },
    {
      id: 'm2',
      sender: 'ai',
      isActionCard: true,
      cards: [
        { title: '上班族春装通勤穿搭', type: '穿搭类', desc: '强调面料高级感与外贸剪裁优势，直击写字楼白领的日常需求。' },
        { title: '外贸原单拆解', type: '货源类', desc: '拆件、分析大牌代工厂的高级工艺细节，强力建立粉丝信任感。' }
      ]
    },
    {
      id: 'm3',
      sender: 'user',
      text: '好的，我现在就去编辑第一篇。对了，我该怎么去追踪内容效果？'
    },
    {
      id: 'm4',
      sender: 'ai',
      text: '追踪效果是极速迭代的关键。在冷启动起步阶段，建议你重点关注以下三个核心维度：\n\n1. **交互率 (Engagement Rate)**：点赞+收藏+评论的总和。如果低于 3%，说明封面图、第一张穿搭图或文案首句钩子需要优化。\n2. **粉丝增长 (Follower Growth)**：内容是否精准转化的核心标志。请时刻关注你的“笔记看后关注比”。\n3. **私域线索数 (Leads count)**：点击获取同款或者私聊的意向客户。'
    }
  ]);

  const [inputText, setInputText] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  // Scroll to bottom
  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages, isTyping]);

  const handleSend = (textToSend: string) => {
    if (!textToSend.trim()) return;

    // Append User Message
    const userMsg: Message = {
      id: Date.now().toString(),
      sender: 'user',
      text: textToSend
    };
    setMessages(prev => [...prev, userMsg]);
    setInputText('');
    setIsTyping(true);

    // Simulate AI response
    setTimeout(() => {
      setIsTyping(false);
      let aiText = '';
      if (textToSend.includes('点击率') || textToSend.includes('点击')) {
        aiText = '要大幅提升笔记点击率（CTR），我们可以重点从两方面着手：\n\n1. **首图（封面图）的视觉对比**：把服装挂在自然光线下，或者采用白领真人日常出入办公室、电梯的通勤抓拍。不要精修棚拍，越真实越有种“随性高级”感。\n2. **首句情绪钩子**：可以用疑问或痛点痛击读者，例如“谁懂啊，早春上班怎么穿才能又不冷又显高级？”，或者“外贸老厂剪裁，专治打工人的通勤尴尬”。';
      } else if (textToSend.includes('竞品')) {
        aiText = '我正在扫描今日最新的小红书爆款同类竞品。数据发现：“大山贸易”昨晚发布的「轻法式衬衫」笔记在发布后 3 小时内赞藏破千。他们的文案核心逻辑是：\n- 痛点直击：桑蚕丝起皱难打理\n- 卖点呈现：我们做免烫防缩水处理，打工人直接机洗即可。\n\n建议我们在本周的 Skill 编辑中，迅速将此特征融合到您的文案创意中！';
      } else {
        aiText = `收到！基于您的提问：“${textToSend}”。我认为对于外贸 SOHO 而言，当前的突破口在于突出【工厂原单】的高品质与【直销极具性价比】的爽点。您可以随时在我们的 [我的智库] 中选用更强大的获客模板，也可以直接开始 [快速创作]。`;
      }

      setMessages(prev => [...prev, {
        id: (Date.now() + 1).toString(),
        sender: 'ai',
        text: aiText
      }]);
    }, 1500);
  };

  return (
    <div id="chat-root" className="bg-[#f3f5fa] h-screen flex flex-col justify-between text-[#191b24] font-sans relative selection:bg-[#0050cb]/20">
      
      {/* Top Header */}
      <header className="bg-white border-b border-[#c2c6d8]/30 shrink-0">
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
            <div className="flex items-center gap-2">
              <span className="w-2.5 h-2.5 bg-emerald-500 rounded-full animate-pulse"></span>
              <div>
                <span className="font-bold text-sm text-[#191b24]">AI 总监</span>
                <span className="text-[10px] text-[#424656] ml-2 font-medium bg-[#ecedfa] px-1.5 py-0.5 rounded-sm">你的专属增长顾问</span>
              </div>
            </div>
          </div>

          <div className="flex items-center gap-3">
            <button 
              onClick={() => onNavigate('playbook')}
              className="px-4 py-2 hover:bg-[#ecedfa] text-[#0050cb] hover:text-[#003fa4] font-bold text-xs rounded-xl border border-[#0050cb]/20 transition-all flex items-center gap-1.5"
            >
              <BookOpen size={14} />
              我的智库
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
      </header>

      {/* Message Chat History */}
      <main className="flex-grow overflow-y-auto px-6 py-8 max-w-4xl w-full mx-auto space-y-6">
        <AnimatePresence>
          {messages.map((msg) => (
            <motion.div
              key={msg.id}
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              className={`flex gap-4 ${msg.sender === 'user' ? 'justify-end' : 'justify-start'}`}
            >
              {/* Avatar left */}
              {msg.sender === 'ai' && (
                <div className="w-9 h-9 rounded-2xl bg-[#0050cb] text-white flex items-center justify-center shrink-0 shadow-md">
                  <Bot size={18} />
                </div>
              )}

              {/* Bubble body */}
              <div className="max-w-2xl space-y-3">
                {msg.text && (
                  <div className={`p-4.5 rounded-2xl text-xs md:text-sm leading-relaxed shadow-xs whitespace-pre-wrap ${
                    msg.sender === 'user'
                      ? 'bg-[#0050cb] text-white rounded-tr-none font-medium'
                      : 'bg-white text-[#191b24] rounded-tl-none border border-neutral-200/60'
                  }`}>
                    {msg.text}
                  </div>
                )}

                {/* If it is an action card inside AI flow */}
                {msg.isActionCard && msg.cards && (
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    {msg.cards.map((card, idx) => (
                      <div 
                        key={idx}
                        className="bg-white p-5 rounded-3xl border border-[#c2c6d8]/40 shadow-sm flex flex-col justify-between hover:border-[#0050cb]/30 hover:shadow-md transition-all group"
                      >
                        <div className="space-y-1.5">
                          <div className="flex justify-between items-center">
                            <span className="px-2 py-0.5 bg-[#ecedfa] text-[#0050cb] text-[10px] font-bold rounded-sm">
                              {card.type}
                            </span>
                            <span className="text-[10px] text-neutral-400 font-semibold">推荐方向</span>
                          </div>
                          <h4 className="font-bold text-sm text-[#191b24] group-hover:text-[#0050cb] transition-colors">
                            {card.title}
                          </h4>
                          <p className="text-xs text-[#424656] leading-relaxed">
                            {card.desc}
                          </p>
                        </div>

                        <button 
                          onClick={() => onNavigate('skill')}
                          className="w-full mt-4 py-2 bg-[#ecedfa] text-[#0050cb] hover:bg-[#0050cb] hover:text-white font-bold text-xs rounded-xl transition-all flex items-center justify-center gap-1 active:scale-95 shadow-xs"
                        >
                          进入 Skill 编辑
                          <ChevronRight size={13} />
                        </button>
                      </div>
                    ))}
                  </div>
                )}
              </div>

              {/* Avatar right */}
              {msg.sender === 'user' && (
                <div className="w-9 h-9 rounded-2xl bg-neutral-200 text-[#424656] flex items-center justify-center shrink-0 border border-neutral-300 shadow-xs">
                  <User size={18} />
                </div>
              )}
            </motion.div>
          ))}

          {/* Typing Indicator */}
          {isTyping && (
            <motion.div 
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              className="flex gap-4 justify-start"
            >
              <div className="w-9 h-9 rounded-2xl bg-[#0050cb] text-white flex items-center justify-center shrink-0 shadow-md">
                <Bot size={18} />
              </div>
              <div className="bg-white px-5 py-3 rounded-2xl rounded-tl-none border border-neutral-200/60 flex items-center gap-1 shadow-xs">
                <span className="w-1.5 h-1.5 bg-neutral-400 rounded-full animate-bounce" style={{ animationDelay: '0ms' }}></span>
                <span className="w-1.5 h-1.5 bg-neutral-400 rounded-full animate-bounce" style={{ animationDelay: '150ms' }}></span>
                <span className="w-1.5 h-1.5 bg-neutral-400 rounded-full animate-bounce" style={{ animationDelay: '300ms' }}></span>
              </div>
            </motion.div>
          )}
        </AnimatePresence>
        <div ref={messagesEndRef} />
      </main>

      {/* Bottom Panel */}
      <footer className="bg-white border-t border-[#c2c6d8]/30 p-4 shrink-0">
        <div className="max-w-4xl mx-auto space-y-4">
          
          {/* Intent Chips */}
          <div className="flex items-center gap-2 overflow-x-auto pb-1.5 scrollbar-thin">
            {[
              '如何提高笔记点击率？',
              '分析竞品账号',
              '制定下周计划',
              '货源建议'
            ].map((chip) => (
              <button
                key={chip}
                onClick={() => handleSend(chip)}
                className="px-4 py-2 bg-neutral-100 hover:bg-[#0050cb]/10 hover:text-[#0050cb] text-[#424656] text-xs font-bold rounded-full transition-all shrink-0 border border-neutral-200/50"
              >
                {chip}
              </button>
            ))}
          </div>

          {/* Text Input Box */}
          <div className="flex items-center gap-3">
            <button className="p-3 bg-neutral-50 hover:bg-neutral-100 text-[#424656] rounded-xl border border-neutral-200/60 transition-colors shrink-0">
              <Plus size={18} />
            </button>
            
            <div className="relative flex-grow">
              <input 
                type="text"
                value={inputText}
                onChange={(e) => setInputText(e.target.value)}
                onKeyDown={(e) => e.key === 'Enter' && handleSend(inputText)}
                placeholder="在此向 AI 总监提问营销方案，例如：‘怎么做私域引流？’..."
                className="w-full bg-neutral-50 focus:bg-white text-xs md:text-sm px-4 py-3.5 pr-12 rounded-xl border border-neutral-200 focus:border-[#0050cb]/40 outline-none font-medium transition-colors"
              />
              <button className="absolute inset-y-0 right-3 flex items-center text-neutral-400 hover:text-[#0050cb] transition-colors">
                <Mic size={18} />
              </button>
            </div>

            <button 
              onClick={() => handleSend(inputText)}
              className="p-3.5 bg-[#0050cb] text-white rounded-xl hover:bg-[#003fa4] transition-all shadow-md active:scale-95 shrink-0"
            >
              <Send size={16} />
            </button>
          </div>

        </div>
      </footer>

    </div>
  );
}
```

