# **Designing Data-Intensive Applications**

**저자:** Martin Kleppmann (O'Reilly Media)
<br>

『Designing Data-Intensive Applications』(데이터 중심 애플리케이션 설계)의 머리말(Preface) 전체 번역입니다. 원문을 요약하지 않고 전문을 그대로 옮겼습니다.

저장 위치: `tech/databases/Designing Data-Intensive Applications/00. 머리말/Readme.md`
<br>
<br>
<br>

---

## 머리말 (Preface)

최근 몇 년간 소프트웨어 엔지니어링 분야, 특히 서버 측과 백엔드 시스템에서 일해 오셨다면, 데이터 저장 및 처리와 관련된 수많은 유행어(buzzword)의 홍수에 시달려 보셨을 것입니다. NoSQL! 빅데이터(Big Data)! 웹 스케일(Web-scale)! 샤딩(Sharding)! 최종적 일관성(Eventual consistency)! ACID! CAP 정리! 클라우드 서비스! 맵리듀스(MapReduce)! 실시간(Real-time)!

지난 10년간 우리는 데이터베이스, 분산 시스템, 그리고 그 위에 애플리케이션을 구축하는 방식에서 흥미로운 발전을 많이 목격했습니다. 이러한 발전을 이끈 원동력은 다양합니다.

- 구글(Google), 야후!(Yahoo!), 아마존(Amazon), 페이스북(Facebook), 링크드인(LinkedIn), 마이크로소프트(Microsoft), 트위터(Twitter) 같은 인터넷 기업들이 방대한 양의 데이터와 트래픽을 처리하게 되면서, 그러한 규모를 효율적으로 다룰 수 있는 새로운 도구를 만들어낼 수밖에 없었습니다.
- 기업들은 민첩하게 움직이고, 가설을 저렴한 비용으로 검증하며, 개발 주기를 짧게 가져가고 데이터 모델을 유연하게 유지함으로써 새로운 시장 통찰에 빠르게 대응할 필요가 있습니다.
- 자유·오픈소스 소프트웨어(FOSS)가 크게 성공을 거두면서, 이제 많은 환경에서 상용 소프트웨어 또는 자체 제작(bespoke in-house) 소프트웨어보다 선호되고 있습니다.
- CPU 클록 속도는 거의 증가하지 않고 있지만, 멀티코어 프로세서가 표준이 되었고 네트워크도 점점 빨라지고 있습니다. 이는 병렬성(parallelism)이 앞으로 계속 커질 수밖에 없다는 뜻입니다.
- 소규모 팀에서 일하더라도 이제는 아마존 웹 서비스(AWS)와 같은 IaaS(Infrastructure as a Service) 덕분에 여러 대의 머신, 심지어 여러 지리적 리전에 걸쳐 분산된 시스템을 구축할 수 있습니다.
- 이제 많은 서비스가 고가용성(highly available)을 유지할 것으로 기대되며, 장애나 유지보수로 인한 장시간 서비스 중단은 점점 더 용납되지 않고 있습니다.

데이터 중심 애플리케이션(data-intensive applications)은 이러한 기술 발전을 활용해 가능한 일의 경계를 넓혀 가고 있습니다. CPU 사이클이 병목이 되는 연산 중심(compute-intensive) 애플리케이션과 달리, 데이터의 양, 데이터의 복잡성, 또는 데이터가 변하는 속도 등 **데이터가 주된 과제**인 애플리케이션을 데이터 중심(data-intensive) 애플리케이션이라고 부릅니다.

데이터 중심 애플리케이션이 데이터를 저장하고 처리하는 데 도움을 주는 도구와 기술들은 이러한 변화에 빠르게 적응해 왔습니다. 새로운 유형의 데이터베이스 시스템("NoSQL")이 많은 주목을 받아 왔지만, 메시지 큐, 캐시, 검색 인덱스, 배치 및 스트림 처리 프레임워크와 관련 기술들 역시 매우 중요합니다. 많은 애플리케이션이 이들을 적절히 조합해 사용합니다.

이 분야를 가득 채운 유행어들은 새로운 가능성에 대한 열정을 보여 주는 신호이며, 그 자체로는 좋은 일입니다. 하지만 소프트웨어 엔지니어와 아키텍트로서 훌륭한 애플리케이션을 만들고자 한다면, 여러 기술과 그 트레이드오프에 대해 기술적으로 정확하고 정밀한 이해를 갖추어야 합니다. 그러한 이해를 얻으려면 유행어 너머로 더 깊이 파고들어야 합니다.

다행히 빠른 기술 변화 이면에는 특정 도구의 어떤 버전을 쓰든 변함없이 참으로 남는 영속적인 원칙들이 있습니다. 그 원칙들을 이해하면 각 도구가 어디에 알맞은지, 어떻게 잘 활용할 수 있는지, 그리고 어떤 함정을 피해야 하는지를 파악할 수 있는 위치에 서게 됩니다. 바로 이 지점에서 이 책이 역할을 합니다.

이 책의 목표는 데이터를 처리하고 저장하기 위한 다양하고 빠르게 변하는 기술 지형을 헤쳐 나가도록 돕는 것입니다. 이 책은 특정 도구 하나의 튜토리얼이 아니며, 딱딱한 이론으로 가득한 교과서도 아닙니다. 대신 우리는 성공적인 데이터 시스템의 사례들—많은 인기 애플리케이션의 기반을 이루며 매일 프로덕션 환경에서 확장성, 성능, 신뢰성 요구사항을 충족해야 하는 기술들—을 살펴볼 것입니다.

우리는 그 시스템들의 내부를 파헤치고, 핵심 알고리즘을 분석하며, 그 원칙과 시스템들이 감수해야 하는 트레이드오프를 논의할 것입니다. 이 여정에서 우리는 데이터 시스템을 바라보는 유용한 사고방식—단순히 어떻게 동작하는지뿐 아니라, 왜 그렇게 동작하는지, 그리고 우리가 어떤 질문을 던져야 하는지—을 찾아보고자 합니다.

이 책을 읽고 나면 어떤 목적에 어떤 종류의 기술이 적합한지 판단하고, 좋은 애플리케이션 아키텍처의 기반을 이루도록 도구들을 어떻게 조합할 수 있는지 이해하는 데 유리한 고지에 서게 될 것입니다. 데이터베이스 스토리지 엔진을 처음부터 직접 구현할 수 있게 되지는 않겠지만, 다행히 그런 일이 필요한 경우는 드뭅니다. 대신 시스템이 내부에서 무엇을 하고 있는지에 대한 좋은 직관을 기르게 되어, 시스템의 동작을 추론하고, 올바른 설계 결정을 내리며, 발생할 수 있는 문제를 추적해 해결할 수 있게 될 것입니다.

---

## 누가 이 책을 읽어야 할까요? (Who Should Read This Book?)

데이터를 저장하거나 처리하기 위한 일종의 서버/백엔드를 갖추고 있고 인터넷을 사용하는 애플리케이션(예: 웹 애플리케이션, 모바일 앱, 인터넷 연결 센서 등)을 개발하고 계신다면, 이 책은 바로 여러분을 위한 책입니다.

이 책은 코딩을 사랑하는 소프트웨어 엔지니어, 소프트웨어 아키텍트, 그리고 기술 관리자를 위한 책입니다. 특히 자신이 맡은 시스템의 아키텍처에 대해 결정을 내려야 할 때—예를 들어 주어진 문제를 해결할 도구를 선택하고 그것을 가장 잘 적용할 방법을 찾아야 할 때—매우 유용합니다. 하지만 사용할 도구를 직접 선택할 수 없는 상황이더라도, 이 책은 그 도구들의 강점과 약점을 더 잘 이해하는 데 도움이 될 것입니다.

웹 기반 애플리케이션이나 네트워크 서비스를 구축해 본 경험이 어느 정도 있어야 하며, 관계형 데이터베이스와 SQL에 익숙해야 합니다. 비관계형 데이터베이스나 기타 데이터 관련 도구를 알고 계신다면 도움이 되지만 필수는 아닙니다. TCP와 HTTP 같은 일반적인 네트워크 프로토콜에 대한 전반적인 이해가 있으면 도움이 됩니다. 이 책에서는 어떤 프로그래밍 언어와 프레임워크를 사용하시는지는 중요하지 않습니다.

다음 중 하나라도 해당된다면 이 책이 값지게 느껴지실 것입니다.

- 수백만 명의 사용자를 지원하는 웹이나 모바일 앱처럼, 데이터 시스템을 확장 가능하게 만드는 방법을 배우고 싶습니다.
- 애플리케이션을 고가용성(다운타임 최소화)으로 만들고 운영 측면에서도 견고하게 만들어야 합니다.
- 시스템이 커지고 요구사항과 기술이 변하더라도, 장기적으로 유지보수하기 더 쉽게 만드는 방법을 찾고 있습니다.
- 사물이 동작하는 방식에 자연스러운 호기심이 있고, 주요 웹사이트와 온라인 서비스 내부에서 무슨 일이 일어나는지 알고 싶습니다. 이 책은 다양한 데이터베이스와 데이터 처리 시스템의 내부 구조를 파헤치며, 그 설계에 담긴 명석한 사고를 탐구하는 큰 즐거움을 줍니다.

확장 가능한 데이터 시스템을 논의할 때, 사람들은 종종 "당신은 구글이나 아마존이 아닙니다. 규모 걱정은 그만하고 그냥 관계형 데이터베이스를 쓰세요."라는 식의 말을 하곤 합니다. 이 말에는 일리가 있습니다. 필요하지도 않은 규모에 대비해 구축하는 것은 헛된 노력일 수 있고, 유연하지 못한 설계에 갇히게 만들 수도 있습니다. 사실상 일종의 성급한 최적화(premature optimization)인 셈입니다. 하지만 작업에 맞는 올바른 도구를 선택하는 것 역시 중요하며, 서로 다른 기술은 각자의 강점과 약점을 지닙니다. 앞으로 살펴보겠지만, 관계형 데이터베이스는 중요하지만 데이터를 다루는 데 있어 유일한 최종 해답은 아닙니다.

---

## 이 책의 범위 (Scope of This Book)

이 책은 특정 소프트웨어 패키지나 API를 설치하거나 사용하는 상세한 지침을 제공하려 하지 않습니다. 그런 내용에 대해서는 이미 문서가 충분히 많기 때문입니다. 대신 우리는 데이터 시스템의 근간을 이루는 다양한 원칙과 트레이드오프를 논의하고, 서로 다른 제품들이 내린 각기 다른 설계 결정을 탐구합니다.

전자책 에디션에는 온라인 자료 전문으로 연결되는 링크를 포함했습니다. 모든 링크는 출판 시점에 검증되었지만, 웹의 특성상 아쉽게도 링크가 자주 끊어지곤 합니다. 끊어진 링크를 만나거나 종이책으로 읽고 계신다면 검색 엔진을 이용해 참고 자료를 찾아보실 수 있습니다. 학술 논문의 경우 구글 스칼라(Google Scholar)에서 제목을 검색하면 무료로 열람 가능한 PDF 파일을 찾을 수 있습니다. 또는 최신 링크를 유지 관리하고 있는 https://github.com/ept/ddia-references 에서 모든 참고 자료를 찾으실 수 있습니다.

우리는 주로 데이터 시스템의 아키텍처와 그것들이 데이터 중심 애플리케이션에 통합되는 방식을 살펴봅니다. 이 책에는 배포, 운영, 보안, 관리 등의 영역까지 다룰 지면이 없습니다. 그러한 주제들은 복잡하고 중요하며, 이 책에서 피상적인 곁가지 메모로 다루어서는 그 가치를 제대로 전할 수 없습니다. 그것들은 각각 별도의 책 한 권 분량으로 다룰 만한 주제들입니다.

이 책에서 설명하는 많은 기술들은 '빅데이터(Big Data)'라는 유행어의 영역에 속합니다. 그러나 "빅데이터"라는 용어는 너무 남용되고 정의가 불명확해서 진지한 엔지니어링 논의에서는 유용하지 않습니다. 이 책에서는 단일 노드 대 분산 시스템(single-node versus distributed systems), 또는 온라인/대화형 대 오프라인/배치 처리 시스템(online/interactive versus offline/batch processing systems)처럼 덜 모호한 용어를 사용합니다.

이 책은 자유·오픈소스 소프트웨어(FOSS)에 우호적인 편입니다. 소스 코드를 읽고, 수정하고, 실행해 보는 것이 무언가가 어떻게 동작하는지 세세하게 이해하는 훌륭한 방법이기 때문입니다. 개방형 플랫폼은 벤더 종속(vendor lock-in)의 위험도 줄여 줍니다. 하지만 적절한 경우에는 상용 소프트웨어(비공개 소스 소프트웨어, SaaS, 또는 논문·문헌으로만 설명되고 공개적으로 출시되지 않은 기업의 사내 소프트웨어)도 함께 다룹니다.

---

## 이 책의 구성 (Outline of This Book)

이 책은 세 개의 부(Part)로 구성되어 있습니다.

1. **1부(Part I)**에서는 데이터 중심 애플리케이션의 설계를 뒷받침하는 근본적인 아이디어들을 논의합니다. 1장에서는 우리가 실제로 달성하고자 하는 목표인 신뢰성(reliability), 확장성(scalability), 유지보수성(maintainability)이 무엇인지, 이를 어떻게 생각해야 하는지, 그리고 어떻게 달성할 수 있는지를 다루며 시작합니다. 2장에서는 여러 가지 다른 데이터 모델과 쿼리 언어를 비교하고, 각각이 어떤 상황에 적합한지 살펴봅니다. 3장에서는 스토리지 엔진, 즉 데이터베이스가 나중에 효율적으로 다시 찾을 수 있도록 디스크 위에 데이터를 어떻게 배치하는지 이야기합니다. 4장에서는 데이터 인코딩(직렬화) 형식과 시간에 따른 스키마 진화로 넘어갑니다.
2. **2부(Part II)**에서는 한 대의 머신에 저장된 데이터에서 여러 머신에 분산된 데이터로 넘어갑니다. 이는 확장성을 위해 종종 필요하지만, 그에 따른 고유하고 다양한 과제를 동반합니다. 먼저 복제(replication, 5장), 파티셔닝/샤딩(partitioning/sharding, 6장), 트랜잭션(transactions, 7장)을 논의합니다. 그런 다음 분산 시스템에서 발생하는 문제들(8장)과, 분산 시스템에서 일관성(consistency)과 합의(consensus)를 달성한다는 것이 무엇을 의미하는지(9장)를 더 자세히 파고듭니다.
3. **3부(Part III)**에서는 다른 데이터셋으로부터 새로운 데이터셋을 파생(derive)시키는 시스템들을 논의합니다. 파생 데이터는 주로 이기종(heterogeneous) 시스템에서 나타납니다. 즉, 하나의 데이터베이스만으로 모든 것을 잘 처리할 수 없을 때, 애플리케이션은 여러 개의 서로 다른 데이터베이스, 캐시, 인덱스 등을 통합해야 합니다. 10장에서는 파생 데이터에 대한 배치 처리(batch processing) 접근 방식으로 시작하고, 11장에서는 이를 바탕으로 스트림 처리(stream processing)로 확장합니다. 마지막으로 12장에서는 모든 내용을 하나로 묶어 미래에 신뢰할 수 있고 확장 가능하며 유지보수하기 쉬운 애플리케이션을 구축하기 위한 접근 방식을 논의합니다.

---

## 참고 문헌 및 추가 읽을거리 (References and Further Reading)

이 책에서 논의하는 대부분의 내용은 이미 다른 어딘가에서 어떤 형태로든—컨퍼런스 발표, 연구 논문, 블로그 글, 코드, 버그 트래커, 메일링 리스트, 그리고 엔지니어링 구전(engineering folklore) 등에서—언급된 바 있습니다. 이 책은 다양한 출처에서 나온 가장 중요한 아이디어들을 요약하고, 본문 전반에 걸쳐 원전 문헌으로 이어지는 포인터를 제공합니다. 각 장 끝에 있는 참고 문헌은 특정 분야를 더 깊이 탐구하고 싶을 때 훌륭한 자료가 되며, 대부분 온라인에서 무료로 열람할 수 있습니다.

---

## O’Reilly Safari

Safari(구 Safari Books Online)는 기업, 정부 기관, 교육자, 그리고 개인을 위한 멤버십 기반의 교육 및 레퍼런스 플랫폼입니다.

회원은 O’Reilly Media, Harvard Business Review, Prentice Hall Professional, Addison-Wesley Professional, Microsoft Press, Sams, Que, Peachpit Press, Adobe, Focal Press, Cisco Press, John Wiley & Sons, Syngress, Morgan Kaufmann, IBM Redbooks, Packt, Adobe Press, FT Press, Apress, Manning, New Riders, McGraw-Hill, Jones & Bartlett, Course Technology 등을 포함한 250개 이상의 출판사가 제공하는 수천 권의 도서, 교육 동영상, 러닝 패스(Learning Paths), 인터랙티브 튜토리얼, 큐레이션된 재생목록에 접근할 수 있습니다.

더 자세한 정보는 http://oreilly.com/safari 에서 확인해 주세요.

---

## 문의 방법 (How to Contact Us)

이 책에 대한 의견이나 질문은 출판사로 보내 주시기 바랍니다.

O’Reilly Media, Inc.  
1005 Gravenstein Highway North  
Sebastopol, CA 95472  
800-998-9938 (미국 또는 캐나다)  
707-829-0515 (국제 또는 지역)  
707-829-0104 (팩스)

이 책의 정오표(errata), 예제, 기타 추가 정보를 모아 둔 웹페이지가 마련되어 있습니다. http://bit.ly/designing-data-intensive-apps 에서 확인하실 수 있습니다.

이 책에 대해 의견을 남기거나 기술적인 질문을 하시려면 bookquestions@oreilly.com 으로 이메일을 보내 주세요.

저희 도서, 강좌, 컨퍼런스 및 소식에 대한 더 자세한 정보는 웹사이트 http://www.oreilly.com 을 참고하시기 바랍니다.

페이스북: http://facebook.com/oreilly  
트위터: http://twitter.com/oreillymedia  
유튜브: http://www.youtube.com/oreillymedia

---

## 감사의 글 (Acknowledgments)

이 책은 수많은 다른 사람들의 아이디어와 지식을 하나로 모으고 체계화한 결과물로, 학계의 연구와 산업 현장의 실무 경험을 모두 결합했습니다. 컴퓨팅 분야에서는 새롭고 반짝이는 것에 끌리기 쉽지만, 저는 이전에 이미 이루어진 것들로부터 우리가 배울 점이 엄청나게 많다고 생각합니다. 이 책에는 글, 블로그 게시물, 강연, 문서 등 800개가 넘는 참고 문헌이 실려 있으며, 그것들은 저에게 값을 매길 수 없는 학습 자원이 되어 주었습니다. 지식을 공유해 주신 이 자료들의 저자분들께 깊이 감사드립니다.

또한 시간을 내어 아이디어를 논의하거나 제게 차근차근 설명해 주신 많은 분들 덕분에 개인적인 대화를 통해서도 정말 많은 것을 배웠습니다. 특히 Joe Adler, Ross Anderson, Peter Bailis, Márton Balassi, Alastair Beresford, Mark Callaghan, Mat Clayton, Patrick Collison, Sean Cribbs, Shirshanka Das, Niklas Ekström, Stephan Ewen, Alan Fekete, Gyula Fóra, Camille Fournier, Andres Freund, John Garbutt, Seth Gilbert, Tom Haggett, Pat Helland, Joe Hellerstein, Jakob Homan, Heidi Howard, John Hugg, Julian Hyde, Conrad Irwin, Evan Jones, Flavio Junqueira, Jessica Kerr, Kyle Kingsbury, Jay Kreps, Carl Lerche, Nicolas Liochon, Steve Loughran, Lee Mallabone, Nathan Marz, Caitie McCaffrey, Josie McLellan, Christopher Meiklejohn, Ian Meyers, Neha Narkhede, Neha Narula, Cathy O’Neil, Onora O’Neill, Ludovic Orban, Zoran Perkov, Julia Powles, Chris Riccomini, Henry Robinson, David Rosenthal, Jennifer Rullmann, Matthew Sackman, Martin Scholl, Amit Sela, Gwen Shapira, Greg Spurrier, Sam Stokes, Ben Stopford, Tom Stuart, Diana Vasile, Rahul Vohra, Pete Warden, Brett Wooldridge께 감사드립니다.

초고를 검토하고 피드백을 주시며 이 책의 집필에 소중한 도움을 주신 분들도 여럿 계십니다. 이러한 기여에 대해 Raul Agepati, Tyler Akidau, Mattias Andersson, Sasha Baranov, Veena Basavaraj, David Beyer, Jim Brikman, Paul Carey, Raul Castro Fernandez, Joseph Chow, Derek Elkins, Sam Elliott, Alexander Gallego, Mark Grover, Stu Halloway, Heidi Howard, Nicola Kleppmann, Stefan Kruppa, Bjorn Madsen, Sander Mak, Stefan Podkowinski, Phil Potter, Hamid Ramazani, Sam Stokes, Ben Summers께 특별히 감사드립니다. 물론 이 책에 남아 있을 수 있는 오류나 달갑지 않은 의견에 대한 모든 책임은 전적으로 제게 있습니다.

이 책이 세상에 나올 수 있도록 도와주시고, 저의 더딘 집필 속도와 유별난 요청들을 인내심 있게 받아 주신 편집자 Marie Beaugureau, Mike Loukides, Ann Spencer, 그리고 O’Reilly의 모든 팀원분들께 감사드립니다. 알맞은 표현을 찾을 수 있게 도와주신 Rachel Head께도 감사드립니다. 다른 업무들이 있는 상황에서도 글을 쓸 수 있도록 시간과 자유를 주신 Alastair Beresford, Susan Goodhue, Neha Narkhede, Kevin Scott께도 감사 인사를 전합니다.

각 장의 앞에 실린 지도들을 정성껏 그려 주셔서 정말 아름답고 매력적인 작품으로 만들어 주신 Shabbir Diwan과 Edie Freedman께는 각별한 감사를 드립니다. 지도를 그리자는 다소 파격적인 아이디어를 기꺼이 받아들여 주신 것이 정말 감사할 따름입니다.

마지막으로, 거의 4년이 걸린 이 집필 과정을 제가 끝까지 해낼 수 있도록 곁에서 함께해 준 가족과 친구들에게 사랑을 전합니다. 여러분이 최고입니다.
