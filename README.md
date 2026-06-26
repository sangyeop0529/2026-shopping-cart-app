상품 목록 페이지 → 카트에 담기 버튼 클릭
        ↓
  Zustand store 업데이트
        ↓
헤더 뱃지 숫자 자동 반영 ✨ ← 이게 전역 상태의 핵심 체감 순간
        ↓
  카트 페이지에서도 동일한 store 읽기
---
npm install react-router-dom @tanstack/react-query zustand
npm install tailwindcss @tailwindcss/vite
---
src/
├── components/       # 공통 컴포넌트 (Header 등)
├── pages/            # 페이지 컴포넌트
├── store/            # Zustand store
├── types/            # TypeScript 타입
└── hooks/            # 커스텀 훅