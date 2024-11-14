1. JavaScript & JSX 스타일 가이드
기본 원칙
Airbnb Style Guide를 따릅니다. (ESLint 설정에 포함)
모든 JavaScript 코드에는 최신 문법을 사용하고, 가능한 한 함수형 프로그래밍 스타일을 지향합니다.
세미콜론(;)은 항상 붙입니다.
따옴표: 문자열에는 홑따옴표(')를 사용합니다.
탭 크기: 공백 2칸을 사용합니다.
구체적인 규칙
변수 선언: const를 기본으로 사용하고, 재할당이 필요한 경우 let을 사용합니다. var는 절대 사용하지 않습니다.
화살표 함수: 가능한 한 화살표 함수를 사용하며, this 바인딩이 필요할 때만 전통적인 함수를 사용합니다.
JSX: JSX에서는 여러 줄을 사용할 때 적절하게 줄바꿈을 해 가독성을 높입니다.
jsx
코드 복사
return (
  <Component
    propOne="value"
    propTwo="anotherValue"
  />
);
구조 분해 할당: 객체와 배열은 구조 분해 할당을 적극적으로 활용합니다.
import 순서: 다음 순서대로 import를 정렬합니다.
React 및 주요 라이브러리
외부 패키지
절대 경로로 가져오는 모듈
상대 경로로 가져오는 모듈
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
Prettier: 코드 포맷터로 사용합니다.
ESLint: 실시간으로 코드를 분석하고 스타일 가이드를 준수하도록 합니다.
EditorConfig: 다양한 IDE에서 일관된 코딩 스타일을 유지합니다.
Prettier 설정
Prettier 설치: VSCode에서 Prettier 익스텐션을 설치합니다.
설정: .prettierrc 파일에 다음과 같은 설정을 추가합니다.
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
자동 포맷팅: VSCode 설정에서 format on save 기능을 활성화합니다.
settings.json 예시:
json
코드 복사
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
ESLint 설정
프로젝트 루트에 .eslintrc.js 파일을 생성하고 다음 내용을 추가합니다:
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
main: 프로덕션용 코드만 포함합니다.
develop: 개발 중인 코드가 모이는 브랜치입니다.
feature/branch-name: 새로운 기능을 개발할 때 사용합니다.
bugfix/branch-name: 버그 수정 시 사용합니다.
hotfix/branch-name: 긴급 수정이 필요한 경우 사용합니다.
깃모지 및 커밋 메시지 규칙
커밋 메시지는 한글로 작성하며, 다음의 깃모지를 사용해 변경 내용을 명확하게 구분합니다:
🎉 :tada: 프로젝트 시작
✨ :sparkles: 새로운 기능 추가
🐛 :bug: 버그 수정
📝 :memo: 문서 추가/수정
🚀 :rocket: 배포 관련 작업
🎨 :art: 코드 스타일 개선
🔧 :wrench: 설정 파일 수정
♻️ :recycle: 코드 리팩토링
커밋 메시지 예시
bash
코드 복사
✨ 회원가입 페이지 UI 구현
🐛 비밀번호 입력 시 오류 수정
커밋 메시지 형식
첫 글자는 대문자, 마침표는 생략합니다.
하나의 커밋 메시지는 한 가지 작업만 반영합니다.
