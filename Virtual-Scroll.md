# Virtual Scroll 이란?

virtual scroll은 scroll이 있는 요소에서 사용자가 볼 수 있는 viewport에 있는 요소만 실질적으로 렌더링 하는 기법으로, 이외의 요소들은 스크롤 영역만 차지하고 내부 구현은 하지 않게 하여 렌더링 리소스를 줄일 수 있는 기법이다.

많은 양의 데이터 목록을 화면에 렌더링 하는 경우, 모든 항목을 그리면 성능상 문제를 초래한다.

즉, 10만 개의 데이터를 렌더링 하기 위해 DOM에 10만 개의 노드를 추가하면 Call Stack size error가 발생할 것이다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/41b8562e-7cea-4f48-b8b9-aa601c9c3f3a/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/3d7c71ea-e7dc-4895-9ffa-d0d6f05c0ec2/image.png)

위 사진은 약 400개 정도의 데이터를 렌더링한 사진이다.

개발자 도구를 통해 DOM 트리를 확인해보면 다음과 같이 수많은 데이터들이 전부 추가된 것을 볼 수 있다.

이렇게 모든 데이터를 DOM에 추가하는 것이 아닌 현재 viewport의 스크롤 위치를 계산하여 해당 위치에 맞는 데이터(DOM)만 그려주는 최적화 기법이 virtual scroll이다.

# Virtual Scroll 구현하기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/a41c02e3-5b22-482d-b048-b7417016cfa4/image.png)

- 전체 요소
    - 전체 데이터 높이만큼의 비어있는 박스 영역
    - 실제로 전체 데이터를 렌더링하는 것이 아닌, 전체 데이터가 렌더링 되어 있다고 가정했을 때 그 높이만큼 계산하여 할당해줘야 함
- 실제 렌더링 된 요소들
    - 렌더링을 한 데이터 영역
    - 새롭게 렌더링 될 때마다 해당 영역의 위치를 계산하여 갱신시켜 줘야 함
- viewport
    - 사용자가 실제로 보는 영역

## **구현 with React, tailwindcss**

참고

 https://ji-musclecode.tistory.com/69 

https://pepperminttt.tistory.com/56

### 가상 스크롤을 적용하지 않은 경우

- 코드
    
    ```tsx
    import { useEffect, useState } from "react";
    
    export const App = () => {
      const [data, setData] = useState<JSX.Element[]>();
    
      useEffect(() => {
        const array = [];
        for (let i = 0; i < 1000; i++) {
          array.push(
            <div
              className="h-[100px] m-[10px] border border-black flex gap-3"
              key={i}
            >
              <p>{i}</p>
              <img
                src="https://gratisography.com/wp-content/uploads/2024/10/gratisography-cool-cat-800x525.jpg"
                className="w-[100px]"
              />
              <img
                src="https://letsenhance.io/static/a31ab775f44858f1d1b80ee51738f4f3/11499/EnhanceAfter.jpg"
                className="w-[100px]"
              />
              <img
                src="https://letsenhance.io/static/8f5e523ee6b2479e26ecc91b9c25261e/1015f/MainAfter.jpg"
                className="w-[100px]"
              />
            </div>
          );
        }
        setData(array);
      });
    
      return (
        <div className="relative">
          {/*TotalElements*/}
          <div>
            {/*RenderedElements*/}
            {data}
          </div>
        </div>
      );
    };
    
    ```
    

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/f30fbf6c-53ab-4099-beb2-bc3d013428b5/image.png)

1000개의 요소가 전부 DOM에 추가된 것을 볼 수 있다.

lighthouse 점수는 다음과 같다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/ba070c52-4ca9-4d80-9d87-1f4b24d57a02/image.png)

이제 가상 스크롤을 적용해보자

### 가상 스크롤을 적용한 코드

### 1. 스크롤 위치 확인

가상 스크롤을 구현하기 위해서 가장 먼저 알아야 하는 것은 현재 스크롤이 어디에 위치하고 있는지 확인하는 것임

현재 스크롤 위치를 확인하기 위해서 scroll Event를 window 객체에 추가해보자.

스크롤의 위치는 `window.scrollY`를 통해 알 수 있다.

- 코드
    
    ```tsx
    const [scrollPosition, setScrollPosition] = useState<number>(0);
    	
    const onScroll = () => {
        setScrollPosition(window.scrollY);
    };
    
    useEffect(() => {
    	window.addEventListener("scroll", onScroll);
    	return () => {
    		window.removeEventListener("scroll", onScroll);
    	}
     },[]);
    
    //디버깅용 코드
    useEffect(() => {
    	console.log(scrollPosition);
    },[scrollPosition])
    ```
    

![ViteReactTS-Chrome2025-01-0714-33-20-ezgif.com-video-to-gif-converter.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/3e134314-7212-462e-8ff0-42cdcb43a35e/ViteReactTS-Chrome2025-01-0714-33-20-ezgif.com-video-to-gif-converter.gif)

scroll 위치가 잘 설정되었음을 확인할 수 있다.

이때 스크롤을 할 때 동안 무수히 많은 scroll 이벤트가 발생함도 동시에 알 수 있다.

이를 방지하고자 **쓰로틀링**을 적용해보자.

쓰로틀링을 적용하는 방법은 많이 있지만 `requestAnimationFrame`을 통해 쓰로틀링을 적용해보자

- 코드
    
    ```tsx
    
        
    const [scrollPosition, setScrollPosition] = useState<number>(0);
    
    useEffect(() => {	
    	let isThrottle = false;
      const onScroll = () => {
          if (!isThrottle) {
            window.requestAnimationFrame(() => {
              setScrollPosition(window.scrollY);
              console.log(window.scrollY);
              isThrottle = false;
            });
            isThrottle = true;
          }
        };
      window.addEventListener("scroll", onScroll);
    	return () => {
    		window.removeEventListener("scroll", onScroll);
    	}
     },[]);
    
    //디버깅용 코드
    useEffect(() => {
    	console.log(scrollPosition);
    },[scrollPosition])
    ```
    

![ViteReactTS-Chrome2025-01-0714-40-16-ezgif.com-video-to-gif-converter.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/62b32e49-8454-4b50-bf99-277c3fa57b2d/ViteReactTS-Chrome2025-01-0714-40-16-ezgif.com-video-to-gif-converter.gif)

### 2. 현재 창의 크기 확인하기

스크롤 위치를 확인하였다면 현재 창의 크기를 알아야 한다.

현재 창의 크기를 알아야 현재 화면에 몇 개의 요소가 들어가는 확인할 수 있기 때문임

현재 창의 크기를 확인하는 방법은 `window.innerWidth`, `window.innerHeight` 로 확인할 수 있다.

이때 현재 창의 높이만 알면 되기 때문에 window.innerHeight만 활용하도록 하면 된다.

또한 브라우저의 크기는 사용자가 임의로 바꿀 수 있기 때문에 `resize` 이벤트를 통해 브라우저 창의 크기를 동적으로 설정할 수 있게 한다.

이때도 마찬가지로 브라우저의 창 크기를 조절하는 동안 resize 이벤트가 발생하여 `window.innerHeight` 값을 계속 계산하므로 디바운싱을 적용하여 코드를 작성했다.

- 코드
    
    ```tsx
    const [windowHeight, setWindowHeight] = useState<number>(0);
    
    useEffect(() => {
        let resizeTimeout: number | null = null;
        const onResize = () => {
          if (resizeTimeout) {
            clearTimeout(resizeTimeout);
          }
          resizeTimeout = setTimeout(() => {
            setWindowHeight(window.innerHeight);
            console.log(window.innerHeight);
          }, 300);
        };
    
        window.addEventListener("resize", onResize);
    
        return () => {
          window.removeEventListener("resize", onResize);
        };
      }, []);
    ```
    

<aside>
💡

쓰로틀링 (throttle) : 이벤트가 발생하고서 일정 주기마다 이벤트가 발생되도록 하는 기법

디바운스 (debounce) : 똑같은 이벤트가 발생할 때 마지막 이벤트만 인식하도록 하는 기법

</aside>

### 3. 렌더링할 전체 요소의 크기 구하기

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59ad29b7-f64d-460a-b0e4-e8b72aef0c24/acde411e-db8a-439d-865f-7bdb5ab4bf24/image.png)

이제 전체 요소의 크기를 구하자

만약, 렌더링할 요소의 개수 * 렌더링할 요소의 높이를 하면 전체 높이를 구할 수 있다.

예시에서 렌더링할 요소의 높이는 100px이다.

총 개수는 1000개이기 때문에

전체 요소의 크기는 1000 * 100 = 100,000px이다.

- 코드
    
    ```tsx
    <div
          className="relative"
          style={{ height: `${data ? data.length * 100 : 0}px` }}
        >
          {/*실제 렌더링 할 요소들*/}
        </div>
    ```
    

### 4. 렌더링할 요소들 정하기

이제 뷰포트에 실제로 렌더링할 요소를 정할 차례이다.

예를 들어, 뷰포트의 높이가 430px 이고 렌더링할 요소의 높이가 100px인 경우에는 뷰포트에 몇 개의 요소를 렌더링할 수 있을까?

최대 4개의 요소를 렌더링할 수 있을 것이다. 

⇒ 430 / 100 = 4

이처럼 뷰포트에 렌더링할 요소의 개수는 다음과 같이

`Math.floor(현재 뷰포트의 높이 / 요소의 높이)` 를 통해 구할 수 있다.

그렇다면 i번째 요소부터 i + 렌더링할 요소의 개수 - 1번째 요소를 렌더링하면 되는데 이때 i는 어떻게 구현할 수 있을까?

아래 사진을 보면 쉽게 구할 수 있을 것이다.

https://ji-musclecode.tistory.com/69

https://velog.io/@d0or_hyeok/JS-Virtual-Scroll-%EB%A7%8C%EB%93%A4%EA%B8%B0

https://velog.io/@dev-redo/React-VirtualScroll%EC%9D%84-%EB%A7%8C%EB%93%A4%EC%96%B4%EB%B3%B4%EC%9E%90

https://dev.to/adamklein/build-your-own-virtual-scroll-part-i-11ib