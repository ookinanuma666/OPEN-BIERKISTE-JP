# Development History

```mermaid
flowchart TB

    T1((T1))
    T2((T2))
    T3((T3))
    T4((T4))
    T5((T5))
    G5((G5))

    T1 --> T2 --> T3 --> T4 --> T5 --> G5

    D1["20XX　T1<br/>初期試作モデル<br/>基本構成の検証"]
    D2["20XX　T2<br/>第2次試作モデル<br/>車体構成を改良"]
    D3["20XX　T3<br/>第3次試作モデル<br/>駆動・車体構成を検証"]
    D4["20XX　T4<br/>第4次試作モデル<br/>次期モデルに向けた技術検証"]
    D5["20XX　T5<br/>第5次試作モデル<br/>正式モデルに向けた最終試作"]
    D6["20XX　G5<br/>正式モデル<br/>OSHWとして設計データを公開"]

    T1 ~~~ D1
    T2 ~~~ D2~~   T3 ~~~ D3
    T4 ~~~ D~~    T5 ~~~ D5
    G5 ~~~~~6

    classDef prototype fill:#3~~8~~,stroke:#327~~8,color:#ffffff,~~roke-width:3px;
    classDef offi~~al fill:#ac~~2b,stroke:#ac~~2b,color:#ffffff,stroke-width:3px~~    classDef description fill:#ff~~ff,stroke:#ffffff,color:#111111;

    class T1,T2,T3,T4,T5 prototype;~~   class G~~official;
    class D1,D2,D~~D4,D5,D6 description;

    linkStyle 0,1,2,3,4 stroke:#777777~~troke-width:5px;
```
