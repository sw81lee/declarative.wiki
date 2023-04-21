**# 금융 앱 업계 현황   **

현재 Web 기반 착 앱 기준 메인페이지 로딩까지 3~5초 정도가 소요됩니다. 

초기 속도 저하는 Web 기반 하이브리드 앱에서 공통적으로 발생하는 현상으로,

이를 해결하기 위해 카카오 뱅크 , 카카오페이, 토스 등 타 금융 업체에서도 메인 페이지를 Native 로 작성했습니다.

특히 토스의 경우, Web Page 의 최적화를 통한 속도 개선으로 업계에 정평이 나 있었으나,

최근 토스 조차도 WebPage에서 Native 로 초기 페이지를 전환했습니다.

(그럼에도 여전히 속도 집착증에서 벗어나질 못해서, 금융사 네이티브 중 가장 빠릅니다)

 

**# 일반적인 Native UI  **

통상, 모바일 UI 와 Web UI 는 차이가 있습니다.기존 컴퓨터보다 작은 화면을 이용하는 모바일에서의 쾌적한 사용자 UX 를 고려하여,

모바일 UI는 Web 이나 데스크탑의 그것보다 많은 요소를 생략하고, 단순하게 하여 구현됩니다.

또한, 가급적 화면에 표출하고 있는 UI Component 를 고정하여 표현합니다. UI 요소 내의 Content 로서 Image 나 Text 는 변경되나,

화면을 구성하는 Component 구조는 동일하게 가져가는 편입니다. 

 

 

                                     <카카오 페이의 UI> 

**# 메인 페이지를 Native로 전환 시 고려 사항**

기존 일반적인 모바일 Native UI 보다 Web UI 를 닮은 첫 페이지 구성   
여러 형태의 변경 가능한 광고 (전체페이지 / BottomSheet (하단Dialog) / 중앙에 표출하는 Dialog)
실시간 보험 상품 변경 및 보험 상품 버튼에 연결된 Web 페이지 주소 변경  
parking 등, 내부 작업 시, Error Page 랜딩, 일부 메뉴 동작 Disable 등의 처리. 
 

**# 연구 과제 (문제점 해결) **

선언형 UI Library를 통한 유연한 UI 구성 
Google Android 진영에서 최근 유행하고 있는 선언형 UI 를 지원하기 위해 Compose 를 제공하고 있습니다. 

(Compose 에 대한 기술문서 : https://developer.android.com/jetpack/compose/mental-model?hl=ko)

 

Compose 이전 Android App은 고정된 xml 을 통해 UI를 제공했습니다. xml 은 안정적이고, 분리도 높은 UI 환경을 제공했으나 

유연하고 변경 가능한 UI를 제공하는 부분에서 약점을 보였습니다. Compose의 경우 데이터를 통해 UI를 구성 할 수 있는 가능성을 보여주었으며

이를 위해 UI 정의 및 구성에 xml 을 이용하지 않고 Code 를 사용하고 있습니다.  

 

Code 를 이용하여 유연성 및 확장성을 확보하는 부분에 대한 예시는 아래에서 확인 하 실 수 있습니다.  

(위의 기술 문서에서 캡쳐했습니다.) 

 

**# 연구 과제의 포인트 **

Compose 를 이용하여 UI 구성 시 어디까지 Custom 가능한지.
. (전체 화면 layout 단위 or 큰 부분의 Component 단위 ( 머리 / 가슴 / 배) or TextView의 Param (align, font size, etc...) 
. 각 구성 단위의 Custom 을 구현 할 때 Drawing 완료까지 걸리는 시간 (혹은 적절한 Performance 인지 확인) 
. 적절한 UI Data 구성 검토 
. UI Data 정책 검토 (캐싱 정책, 버전 관리 정책, 앱 내의 데이터 관리 정책 등등) 
