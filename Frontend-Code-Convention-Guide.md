1. JavaScript & JSX 스타일 가이드
기본 원칙
Airbnb Style Guide를 따릅니다. (ESLint 설정에 포함)
최신 문법을 사용하며, 함수형 프로그래밍 스타일을 지향합니다.
**세미콜론(;)**은 항상 붙입니다.
따옴표: 홑따옴표(')를 사용합니다.
탭 크기: 공백 2칸을 사용합니다.
구체적인 규칙
변수 선언: const를 기본으로 사용하고, 필요한 경우에만 let을 씁니다. var는 사용하지 않습니다.
화살표 함수: this 바인딩이 필요할 때를 제외하고는 화살표 함수를 사용합니다.
JSX: 여러 줄로 작성할 때 가독성을 위해 적절히 줄바꿈을 합니다.
jsx
코드 복사
return (
  <Component
    propOne="value"
    propTwo="anotherValue"
  />
);
구조 분해 할당: 객체와 배열은 구조 분해 할당을 사용합니다.
import 순서:
React 및 주요 라이브러리
외부 패키지
절대 경로 모듈
상대 경로 모듈
예시 코드
javascript
코드 복사
import React from 'react';
import PropTypes from 'prop-types';
import { MyComponent } from 'components/MyComponent';
import './App.css';

const MyFunction = ({ text }) => {
  const handleClick = () => {
    console.log('Button clicked');
  };

  return <button onClick={handleClick}>{text}</button>;
};

MyFunction.propTypes = {
  text: PropTypes.string.isRequired,
};

export default MyFunction;
2. VSCode 설정 및 사용 익스텐션
필수 익스텐션
Prettier: 코드 포맷터
ESLint: 실시간 코드 분석
EditorConfig: 일관된 코딩 스타일 유지
Prettier 설정
Prettier 설치: VSCode에서 Prettier 익스텐션을 설치합니다.
설정: .prettierrc 파일에 추가:
json
코드 복사
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "jsxSingleQuote": false,
  "arrowParens": "always"
}
자동 포맷팅 활성화:
json
코드 복사
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
ESLint 설정
.eslintrc.js 파일 생성 후 추가:
javascript
코드 복사
module.exports = {
  env: {
    browser: true,
    es2021: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'airbnb',
  ],
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 12,
    sourceType: 'module',
  },
  plugins: ['react'],
  rules: {
    'react/jsx-filename-extension': [1, { extensions: ['.js', '.jsx'] }],
    'linebreak-style': 0,
  },
};
3. Git 관리 및 깃모지, 커밋 메시지 가이드
Git 브랜치 전략
main: 프로덕션 코드만 포함
develop: 개발용 브랜치
feature/branch-name: 기능 개발용
bugfix/branch-name: 버그 수정용
hotfix/branch-name: 긴급 수정용
깃모지 및 커밋 메시지 규칙
커밋 메시지: 한글로 작성, 깃모지 사용
🎉 :tada: 프로젝트 시작
✨ :sparkles: 새로운 기능 추가
🐛 :bug: 버그 수정
📝 :memo: 문서 추가/수정
🚀 :rocket: 배포 작업
🎨 :art: 코드 스타일 개선
🔧 :wrench: 설정 파일 수정
♻️ :recycle: 코드 리팩토링
커밋 메시지 예시
bash
코드 복사
✨ 회원가입 페이지 UI 구현
🐛 비밀번호 입력 시 오류 수정
커밋 메시지 형식
첫 글자는 대문자로 작성하고, 마침표는 생략합니다.
하나의 메시지에는 한 가지 작업만 포함합니다.