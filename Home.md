Welcome to the qallah-mini wiki!


***Q. 프로젝트에 관한 간략한 설명 부탁드립니다!***
- 하루에 한 번 ! 질문에 답변을 적으며 자신을 되돌아보는 사이트를 만들고 싶었어요.
- 질문들을 서버에 저장해놓고 그때 그때 가져와서 답변을 기록하고 나중에 찾아 볼 수 있게 해두었죠!
- 그래서 회원 가입을 통해 회원 위주의 활동을 하게끔 하였습니다!
- 기존의 졸업프로젝트를 진행하면서 React 를 처음 접하게 되었고 React와 javascript의 조합으로 가능했던 인터랙션한 특징들에 매력을 느껴 react를 더 공부하고 싶었습니다.
- 특히 react는 Virtual DOM을 활용한다고 알고 있어서 바닐라 자바스크립트와 달리 컴포넌트라는 모듈로 분리를 해도 문제가 없고 오히려 전체 DOM을 다시 렌더링 하지 않고
- 모듈을 통해 부분적으로 렌더링하는게 가능하다는 걸 알게 되어서 저의 비루한 코드도 커버하는 높은 퍼포먼스를 보여 줄 것이라 생각했습니다. 그 뒤의 프로젝트에도 계속해서 활용하였습니다.

***Q. 프로젝트의 스펙은 어떻게 되시나요?***
- react + node.js + mySQL(DB) + NCP 입니다.
1. 기획: Figma를 활용해 사이트의 프로토타입을 구축했습니다.
2. 프론트엔드: React.js(사용자 인터페이스 라이브러리)를 사용했습니다. 
- React는 프레임워크가 아닌 라이브러리이기 때문에 단독으로는 다양한 기능을 제공하지 않고 라우팅, Ajax 처리, 상태 관리는 직접 해주어야 합니다.
- 상태 관리는 redux, 사이드 이펙트 (Ajax 콜 등...)관리를 위해서는 redux-saga를 사용했고 라우팅은 직접 설정해주었습니다.
3. 백엔드: Node.js 환경에서 express 라이브러리를 활용했고 DB는 MySQL로 구축했습니다! 관계형 디비가 우리 사이트에 더 적합하다고 판단했습니다.
4. 서버 대여 및 배포에는 NCP(Naver Cloud Platform)을 활용했습니다.

***Q. 개발 기간은 어느정도 소요되었나요?***
- 21/05/14 ~ 21/08/01 (May 2021 ~ Aug 2021)
- 공부한 기간은 3달, 직접 개발한 기간 3달로 총 6개월이었습니다. 순수 개발한 기간만 따지면 3개월이네요!

***Q. 개발하면서 어려웠던 지점이나 개선하고 싶은 점***
- 아무래도 인증(Authorization) 부분이 아니었나 싶습니다.

- 인증 구조

| login.js의 LOGIN_REQUEST 요청 -> login saga가 axios 요청 -> server 측에서 jwt 토큰 발급과 함께 로그인한 유저의 정보 보냄 -> saga는 받고 token을 sessionStorage에 저장하고 유저 정보를 업데이트 한 뒤, LOGIN_SUCCESS 를 보냄 -> store가 state를 LOGIN_SUCCESS에 맞춰 리듀서를 통해 상태관리를 하고 프론트는 그 상태를 읽어 라우팅을 하거나 다른 조치를 취합니다! 

JWT는 어렵지 않게 라이브러리를 발견할 수 있었고 바로 활용했습니다..

```js
import express from 'express';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import auth from '../../middleware/auth';
import config from '../../config/index';
const {JWT_SECRET} = config;

const mdbConn = require('../../database');

const router = express.Router();

// @route   POST api/auth/
// @desc    Auth user
// @access  public

router.post('/', (req, res) => {
  console.log('5.server router/api/auth.js ')
  // 1. req.body에서 필드 입력 정보 추출 (구조 분해)
  const {email, password} = req.body;
  
  // 2. 모든 필드 채워졌는지 Simple validation
  if(!email || !password) {
    return res.status(400).json({msg: "모든 필드를 채워주세요"});
  }
  
  
  // 3. 모든 필드 채워지면 이미 존재하는 유저인지 확인
  
  console.log('Hello', req.body);
  try {
    mdbConn.query(`SELECT * FROM user WHERE email="${email}"`, (err, rows, field) => {
      if(!err) {
        // 존재하는 유저라면 
        if(rows[0] != undefined) {
          // 4. 패스워드 검증
          bcrypt.compare(password, rows[0].pwd, function(err, result) {
            if(!err) {
              if(!result) return res.status(400).json({msg: "비밀번호 틀림"});
              else {
                jwt.sign({id: rows[0].email}, JWT_SECRET, {expiresIn: "2 days"}, (err, token) => {
                  if(err) console.log(err);
                  return res.json({
                    token,
                    user: {
                      email: rows[0].email,
                      name: rows[0].user_name,
                      birth: rows[0].birth
                    }
                  })
                });
              }
            }
          })

          // if(password != rows[0].pwd) {
          //   return res.status(400).json({msg: "비밀번호가 일치하지 않습니다"});
          // }

          // 5. 로그인 후 토큰 값 발행
          console.log('6. 토큰 값 발행 중..')

        } else {
          // 6. 유저가 존재하지 않으면
          return res.status(400).json({msg: "유저가 존재하지 않습니다."});
        }
      }
    })
  } catch(e) {
    console.log(e);
  }
});
```

- 이 코드를 어떻게 하면 개선할 수 있을까 고민해봤는데
- accessToken 만 사용하고 있더라고요 그래서 refreshToken을 도입해서 만료 기한에 대한 부분을 개선하고 싶습니다.


