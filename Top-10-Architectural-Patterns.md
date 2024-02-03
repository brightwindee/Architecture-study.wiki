[[원문: Top 10 Architectural Patterns](https://newsletter.techworld-with-milan.com/p/top-10-architectural-patterns?utm_campaign=post&utm_medium=web) (by DR MILAN MILANOVIĆ)]

In this issue, we talk about:
* [What are the 10 most common Architectural patterns?](#Top_10_Architectural_Patterns)
* [Architecture Patterns from different points of view.](#architecture-patterns-from-different-points-of-view)
* [What is the difference between architectural styles, patterns, and design patterns?](#architecture-styles-patterns-and-design-patterns)
* A free e-book on the architecture of Open-source applications.
<br>

## Top 10 Architectural Patterns (#Link)
소프트웨어 설계는 지정된 요구사항을 충족하기 위해 소프트웨어 시스템의 아키텍처, 구성요소, 모듈 및 인터페이스를 정의합니다. 소프트웨어 설계 단계에서는 시스템의 구조, 동작, 다른 시스템과의 상호 작용을 포함하여 시스템에 대한 높은 수준의 보기를 만듭니다. 여기에는 소프트웨어의 내부 구조와 조직에 대한 의사 결정이 포함됩니다.

소프트웨어 설계 프로세스의 결과물은 소프트웨어 개발팀이 따라야 할 청사진 역할을 하는 일련의 설계 문서 또는 다이어그램입니다. 개발자는 소프트웨어 설계 계획을 따름으로써 최종 제품이 이해관계자의 요구사항을 충족하고 높은 품질을 보장할 수 있습니다.

시간이 지남에 따라 몇 가지 일반적인 소프트웨어 아키텍처 패턴이 등장했습니다. 이는 일반적인 설계 문제에 대한 재사용 가능한 솔루션입니다. 이러한 패턴은 종종 소프트웨어 시스템 설계의 출발점으로 사용되며 특정 아키텍처 문제를 해결하기 위한 일련의 모범 사례를 제공합니다. 이를 통해 설계 복잡성을 줄이고 시스템 유지보수성을 높이며 개발 시간을 단축할 수 있습니다. 또한 안정적이고 확장 가능하며 유지 관리가 용이하고 확장 가능한 소프트웨어 시스템을 설계하기 위한 모범 사례와 입증된 솔루션을 포착합니다.

알아야 할 소프트웨어 아키텍처 설계 패턴은 많지만 가장 중요한 몇 가지 패턴은 다음과 같습니다:

* **계층형 아키텍처** : 이 패턴은 애플리케이션을 논리적 계층으로 나누는 것을 기반으로 하며, 각 계층은 특정 책임이 있고 그 위와 아래의 계층과 상호 작용합니다. 일반적인 애플리케이션에는 프레젠테이션, 비즈니스, 데이터 액세스 레이어가 있을 수 있습니다.

* **마이크로서비스 아키텍처**: 이 패턴은 애플리케이션을 잘 정의된 API를 통해 서로 통신하는 작고 독립적인 서비스로 분해하는 것을 기반으로 합니다. 각 서비스는 독립적이며 단일 비즈니스 기능을 구현해야 합니다. 서비스는 API를 통해 서로 통신할 수 있으며 독립적으로 배포할 수 있습니다.

* **이벤트 중심 아키텍처**: 이 패턴은 이벤트를 사용하여 서로 다른 구성 요소 또는 서비스 간에 통신하며, 이벤트가 시스템의 작업이나 반응을 트리거합니다. 이벤트는 비동기적으로 처리되므로 시스템이 이벤트 처리를 기다리기 위해 멈추지 않으므로 전반적인 효율성이 향상됩니다. 이 패턴은 실시간 응답성과 확장성이 필요한 애플리케이션에 유용합니다.

* **공간 기반 아키텍처**: 독립적이고 자율적인 단위인 '공간'이라는 개념을 중심으로 시스템 구조를 설계하는 소프트웨어 설계 방식입니다. 대용량 분산 시스템에서는 데이터 병목 현상, 네트워크 지연 시간, 그리드 장애를 극복하기 위해 이 방식을 사용하는 경우가 많습니다. 처리와 스토리지를 여러 서버로 분할하여 중앙 서버가 필요하지 않으므로 단일 장애 지점의 문제가 발생하지 않습니다.

* **마이크로커널 아키텍처(플러그인 아키텍처)**: 커널은 최소한의 기능만 제공하고 서비스는 커널 외부의 별도 모듈(플러그인)로 구현하는 접근 방식입니다. 이러한 분리를 통해 개발자는 핵심 시스템 기능에 영향을 주지 않고 시스템 구성 요소를 추가, 수정 또는 제거할 수 있습니다.

* **P2P 아키텍처**: 네트워크의 노드가 클라이언트와 서버의 역할을 모두 수행할 수 있는 분산형 모델로, 중앙 기관 없이도 리소스와 정보를 분산적으로 공유할 수 있습니다. P2P는 블록체인 기술이나 비트토렌트 같은 파일 공유 네트워크에서 사용됩니다.

* **클라우드 네이티브 아키텍처**: 확장성, 안정성, 민첩성을 위해 클라우드 서비스 및 인프라를 활용하여 클라우드 플랫폼에서 실행되도록 애플리케이션을 개발 및 배포하는 패턴입니다. 이식성과 복원력을 극대화하는 서비스 컨테이너화, 기능을 모듈식 구성 요소로 분리하는 설계인 마이크로서비스, 이러한 컨테이너와 서비스를 관리하는 오케스트레이션, 시스템의 원하는 상태를 표현하는 선언적 API가 특징입니다.

* **명령-쿼리 책임 분리 아키텍처(CQRS)**: 이 패턴은 애플리케이션 모델의 명령과 쿼리 책임을 분리하여 애플리케이션을 더 쉽게 확장하고 최적화할 수 있도록 합니다. 명령 측에서는 생성, 업데이트, 삭제 작업을 처리하고 쿼리 측에서는 쿼리를 처리합니다. 이를 통해 성능, 단순성, 확장성을 크게 향상시킬 수 있습니다.

* **육각형 아키텍처(포트 및 어댑터)**: 이 패턴은 애플리케이션을 내부 계층과 외부 계층으로 분리하며, 내부 계층에는 비즈니스 로직이, 외부 계층에는 외부 세계와의 인터페이스가 포함됩니다. 이 패턴을 사용하면 애플리케이션을 사용자, 프로그램, 자동화된 테스트 또는 배치 스크립트에 의해 동등하게 구동할 수 있으며, 최종 런타임 디바이스 및 데이터베이스와 분리하여 개발 및 테스트할 수 있습니다.

* **클린 아키텍처**: 이 패턴은 관심사를 분리하고 구성 요소를 분리하여 시간이 지남에 따라 애플리케이션을 더 쉽게 유지 관리하고 변경할 수 있도록 강조합니다.

***
<br>

## Architecture Patterns from different points of View 
([link](https://newsletter.techworld-with-milan.com/i/125894632/architecture-patterns-from-different-points-of-view))
저희는 아키텍처를 바라보는 시각에 따라 여러 범주에서 몇 가지 아키텍처 스타일과 패턴을 식별했습니다:
* **By Connections** - a way how to connect devices and applications.
* **By Composition** - how we compose internal structures.
* **By Events** - use it to decouple software components in an event-driven manner.
* **By Stream** - how data flow through our system.

![](https://substackcdn.com/image/fetch/f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe2a8d378-956e-4957-87e4-cb7030eeb5ab_2790x1501.png)

***
<br>

## Architecture Styles, Patterns, and Design Patterns
[[원문](https://newsletter.techworld-with-milan.com/i/125894632/architecture-styles-patterns-and-design-patterns)]
아키텍처 스타일, 패턴, 디자인 패턴을 명확히 구분할 필요가 있는 경우를 자주 볼 수 있습니다. 이러한 용어는 종종 명확한 정의가 필요하며 사람마다 다른 의미를 부여합니다. 좀 더 정확하게 정의해 보겠습니다.

### Architectural Styles
아키텍처 스타일과 아키텍처 패턴은 모두 소프트웨어 아키텍처에서 사용되는 디자인 전략입니다. 둘 다 높은 수준의 설계 솔루션을 표현하는 수단을 제공하지만 추상화 수준은 약간 다릅니다.

아키텍처 스타일은 가장 높은 수준의 추상화로, 아키텍처 설계를 통해 코드를 구조화하는 방법을 알려줍니다. 아키텍처 스타일은 시스템의 전체 구조와 상위 수준 모듈을 정의하는 데 도움이 되는 일련의 제약 조건과 가이드라인을 제공하며, 이러한 모듈이 서로 어떻게 연관되고 상호 작용하는지 정의합니다. 아키텍처 스타일의 예는 다음과 같습니다:
* Monolith
* Layered
* Event-driven
* Self-contained Systems
* Microservices
* Space-Based

### Architectural Patterns
아키텍처 패턴은 아키텍처 스타일을 구현하는 방법을 나타내며, 이를 정기적으로 수행할 수 있습니다. 사용자 인터페이스(UI)와 데이터를 분리하는 방법, 내부 모듈이 상호 작용하는 방법, 어떤 레이어를 사용할지 등이 그 예입니다. 패턴은 이러한 유형의 질문에 대한 답을 제공합니다. 또한 일반적으로 코드 베이스와 내부 코드를 구조화하는 방법에도 영향을 미칩니다. 아키텍처 패턴의 예는 다음과 같습니다:
* Model-View-Presenter (MVP)
* Model-View-Controller (MVC)
* Model–View–ViewModel (MVVM)
* Repository Pattern
* Publish-Subscribe Pattern

### Design Patterns
디자인 패턴은 코드 베이스의 더 작은 영역에 초점을 맞추고 영향력이 미미하다는 점에서 아키텍처 패턴과 다릅니다(로컬 문제에 집중). 그럼에도 불구하고 디자인 패턴은 소프트웨어 설계의 일반적인 문제에 대한 구체적인 해결책입니다. 여기에는 클래스 생성을 하나의 객체로만 제한하거나 객체의 내부 상태가 변경될 때 모든 종속 객체에 통지하는 것 등이 포함될 수 있습니다. 이러한 패턴은 "Design Patterns: Elements of Reusable Object-Oriented Software"라는 책에 설명되어 있습니다.

패턴에는 세 가지 그룹이 있습니다:
* **Creational**: Factory Method, Builder, Singleton, etc.

* **Structural**: Adapter, Bridge, Decorator, etc.

* **Behavioral**: Command, Iterator, State, Strategy, etc.
![](https://substackcdn.com/image/fetch/w_1272,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff96e490a-912d-41a0-a303-367538824b1e_3412x2205.png)

Check the complete list of patterns here: [Design Patterns by Refactoring Guru](https://refactoring.guru/design-patterns)