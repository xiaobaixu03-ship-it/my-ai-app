# App\.tsx

```JavaScript
import { useState } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { PageId } from './types';
import LandingPage from './components/LandingPage';
import Dashboard from './components/Dashboard';
import PlaybookMarket from './components/PlaybookMarket';
import SkillEditor from './components/SkillEditor';
import BrainSolutions from './components/BrainSolutions';
import AIDirectorChat from './components/AIDirectorChat';
import DiagnosisWizard from './components/DiagnosisWizard';
import ReplayCenter from './components/ReplayCenter';
import AIPeipaoCompanion from './components/AIPeipaoCompanion';

export default function App() {
  // Navigation history stack to support back functionality
  const [history, setHistory] = useState<PageId[]>(['landing']);
  
  const currentPage = history[history.length - 1];
  const canGoBack = history.length > 1;

  const handleNavigate = (page: PageId) => {
    // Avoid double-stacking the same page consecutively
    if (currentPage === page) return;
    setHistory((prev) => [...prev, page]);
  };

  const handleGoBack = () => {
    if (canGoBack) {
      setHistory((prev) => prev.slice(0, -1));
    }
  };

  const handleGoHome = () => {
    setHistory(['landing']);
  };

  // Render current view
  const renderView = () => {
    switch (currentPage) {
      case 'landing':
        return (
          <LandingPage 
            onNavigate={handleNavigate} 
            canGoBack={canGoBack}
            onGoBack={handleGoBack}
          />
        );
      case 'dashboard':
        return (
          <Dashboard 
            onNavigate={handleNavigate} 
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      case 'playbook':
        return (
          <PlaybookMarket 
            onNavigate={handleNavigate} 
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      case 'skill':
        return (
          <SkillEditor 
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      case 'brain':
        return (
          <BrainSolutions 
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      case 'chat':
        return (
          <AIDirectorChat 
            onNavigate={handleNavigate} 
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      case 'diagnosis':
        return (
          <DiagnosisWizard 
            onNavigate={handleNavigate}
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      case 'replay':
        return (
          <ReplayCenter 
            onGoBack={handleGoBack}
            onGoHome={handleGoHome}
          />
        );
      default:
        return <LandingPage onNavigate={handleNavigate} canGoBack={canGoBack} onGoBack={handleGoBack} />;
    }
  };

  return (
    <div className="min-h-screen bg-[#faf8ff] select-none">
      <AnimatePresence mode="wait">
        <motion.div
          key={currentPage}
          initial={{ opacity: 0, y: 12 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -12 }}
          transition={{ duration: 0.35, ease: 'easeInOut' }}
          className="w-full min-h-screen"
        >
          {renderView()}
        </motion.div>
      </AnimatePresence>

      {/* 7x24H Floating AI Companion & Coach */}
      <AIPeipaoCompanion currentView={currentPage} />
    </div>
  );
}
```

