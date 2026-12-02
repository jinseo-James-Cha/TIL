self-preference bias 문제 -> subagent 여러 책임/역할을 나눠서 일을 처리하게 한다.
=> 서로 다른 에이전트를 사용하고 서로 다른 세션으로 서로 다른 컨텍스트, 백그라운드를 가지고 결과물에 대한 보다 객관적인 판단을 요구한다.
=> 하나의 에이전트로 모든일을 처리할때 점점더 context window가 커지고 그에따른 compact작업이 들어가면 어느순간 컨텍스트는 부실해지고 작업결과물의 성공률은 현저히 떨어지게된다.
=> 작업별 종류별 역할을 나누고 그에 맞는 컨텍스트만을 다르게끔 나눠서 작업하게 한다
=> researcher, builder, tester and so on...
=> .claude/agents/research.md and others too.

- 실제로 subagent를 사용해보니 따로 세션이 생겨서 메인세션는 사용되지않는다. 마치 또다른 탭에서 작업하는거처럼 보인다.
- 섭 에이전트의 작업이 끝나면 그걸 가지고 메인에서 판단을 이어가거나 작업을 이어갈 수 있다.


### 무조건 여러명의 subagent로 사용하는게 좋은가? 무조건적인 분할이 필요한가?
- 실제 사용을 봤을때, ai가 발전될 수록, 버전이 업그레이드 될 수록, 알아서 최적화를 하고, 알아서 잘 작업하기때문에 multi agent가 제일 좋다고는 못한다.
- 쉽게말해선, 옛날에는 기술적으로 잘 나눠서 리소스를 사용해야 좋은 결과물이 나온다고 하지만, 이제는 알아서 AI가 AI스럽게 최적화하고 작업을 나눠서 잘한다.
- 무조건적인, multi agents, subagents보다는 실제로 필요한가? 왜? 굳이? 비용적? 효율적? 독립적? 등등 따져봐야한다.

- 모든 프롬프트에 여러 에이전트에게 다 일을 각각시켜야해? 만약 그렇다면 더 비용이 드는 것. 진짜 꼭 필요할때아니면, 오히려 더 많은 비용을 초래할 수 있다.
- 기획, 검토등 세부작업과 자세하고 세밀한 작업이 필요될수록 높은 수준의 모델을 사용하고, 반대로 간단하거나 반복적인것은 상대적으로 가벼운 모델로 처리할 수도 있다.
- 매번 무겁고, 비싸고, 최고 수준의 모델은 비용, 속도등에 있어 적합하지않다.
- 작업자에게 model이라는 키값으로 그 ai모델이 선택된다.


### 위임이 유리한 조건판단하기
- 모든 일을 subagent에게 위임해서 처리해? 아니라면 무슨 조건으로 그걸 판단해야할까?
- 맡기는데도 값이 든다. 1. 시킬일 정리해서 넘기기 2. 지침과 프로젝트 상태를 읽기 3. 맡은 일 시작 4. 결과 정리해서 다시 건네기
- 이러한 과정때문에 간단한 작업은 비효율적이다. 저런 시퀀스를 모두 해야하기 때문이다.
- 전부 맡기거나 전부 직접하는것은 최악! 
- 처음부터 여섯 에이전트로 시작하기보다는 필요에 의해 하나씩 추가해보자!


Quiz
? What needs to be defined first in the test-first pattern before implementing the functionality? 
-> feature pass criteria and failure cases

? What pattern should be applied in Claude code to mitigate its own preference bias?
-> using the subagent pattern => can effectively mitigate self-preference bias through context isolation and role specific worker definitions 

? How should model tiers be applied when expanding subagents to optimize token costs?
-> Applied differentials depending on the nature of the work

? What are the decisive trade-off criteria when calling a subagent?
-> costs incurred and task size => analyze the additional cost, task size and context dependence to determine whether to delegate.

? What is the primary goal of subagent expansion strategy presented in the given note?
-> Parallel procession conditions and incremental ddexpansion
