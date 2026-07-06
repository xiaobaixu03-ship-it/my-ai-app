# types\.ts

```TypeScript
export type PageId = 'landing' | 'dashboard' | 'brain' | 'skill' | 'playbook' | 'chat' | 'replay' | 'diagnosis';

export interface Task {
  id: string;
  text: string;
  completed: boolean;
}

export interface Playbook {
  id: string;
  title: string;
  skillsCount: number;
  duration: string;
  dailyTime: string;
  tags: string[];
  icon: string;
  category: string;
}

export interface ContentAsset {
  id: string;
  title: string;
  keywords: string[];
  platform: string;
  date: string;
  usageCount: number;
}
```

