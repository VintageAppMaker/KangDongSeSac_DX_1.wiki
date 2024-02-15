
### 😅 프로젝트는 팀웍임을 잊지말자

```mermaid
classDiagram
      Project <|-- 개발자
      Project <|-- 기획자
      Project <|-- 디자이너
      Project <|-- QA

      Project : + 이슈관리
      Project : + 일정관리
      Project: + 이슈판단()
      Project: + 업무할당()
      Project: + 업무협의()

      PM <|-- Project

      class 개발자{
          + 기술책임
          + 기술지원
          + 일정안에_개발()
      }
      class 기획자{
          + 서비스 기획
          + UI/UX 기획
          + 제품_서비스_고민()
      }
      class 디자이너{
          + UI_Design
          + UI_퍼블리싱()
      }
      class QA{
          + 제품테스트
          + 기계처럼_철저히_테스트()
      } 

     class PM{
          + 이슈해결
          + 과제종료
          - 업무이해력()
          - 학습능력()
          - 소통능력()
          - 문제해결력()
      } 
```
