** yena/crag-detail 브랜치에서 암장 리스트 상세 페이지 구현 후 작성합니다.

### 🛍 Router.js 코드
* react-router-dom의 6버전에서 아래같은 방법 말고 상대 경로로 구현하는 방법이 있다고 하는데 찾으면 나중에 내용 추가해보겠습니다.
* 헤더나 Layout은 실험해본 결과 **Routes 바로 아래에 컴포넌트를 두고 Route들을 모두 하위에 위치**시키면 모든 페이지에 적용될 것 같습니다. 
```
export const Router = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path='/' element={<Main />}></Route>
        <Route path='/crag' element={<CragList />} />
        <Route path='/crag/:cragId' element={<CragDetail />} />
        <Route path='/community' element={<Community />} />
        <Route path='/*' element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
};
```

### 🎯 클릭 시 페이지 이동 및 데이터 전달하기
* 구글에 검색하면 **useNavigate + Link 조합**이 많이 나오는데, 이 조합은 **상단 헤더의 메뉴(텍스트)**에 적용하면 좋을 것 같습니다. (검색한 모든 예시의 children이 텍스트였음)
* 저는 children이 텍스트가 아닌 컴포넌트였고, **데이터를 추가로 전달**해야 했기 때문에 useNavigate를 사용했습니다.

```
export const Card = ({ cragInfo }) => {
  const navigate = useNavigate(); // useNavigate 선언

  const { id, title, address, price } = cragInfo;

  return (
    <div
      onClick={() => {
        console.log('카드 클릭!');
        navigate(`/crag/${id}`, { state: { id, cragInfo } }); // 형태: navigate('이동할 링크', { state: { 전달할 데이터 } })
      }}
      className='w-60 h-60 bg-yellow-100 rounded-md overflow-hidden drop-shadow-lg hover: cursor-pointer'
    >
     
    // 관련 없는 코드여서 생략

    </div>
  );
};
```

* 그리고 **navigate로 보낸 데이터를 사용**하기 위해서는 **useLocation**으로 데이터를 꺼내야 합니다.

```
const CragDetail = () => {
  const location = useLocation(); // useLocation 선언
  const [post, setPost] = useState();

  const { id, cragInfo } = location.state; // location.state에서 비구조화 할당으로 데이터를 꺼냄

  // axios로 백엔드에 GET 요청하는 코드

  return <Post post={cragInfo} />; // 꺼낸 데이터 활용
};

```