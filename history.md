## Development History

```mermaid
flowchart TB

    T1(("T1"))
    T2(("T2"))
    T3(("T3"))
    T4(("T4"))
    T5(("T5"))
    G5(("G5"))

    T1 --> T2
    T2 --> T3
    T3 --> T4
    T4 --> T5
    T5 --> G5

    T1 --- D1["20XX　T1<br/>初期試作モデル<br/>基本構成の検証"]
    T2 --- D2["20XX　T2<br/>第2次試作モデル<br/>車体構成を改良"]
    T3 --- D3["20XX　T3<br/>第3次試作モデル<br/>駆動・車体構成を検証"]
    T4 --- D4["20XX　T4<br/>第4次試作モデル<br/>次期モデルに向けた技術検証"]
    T5 --- D5["20XX　T5<br/>第5次試作モデル<br/>正式モデルに向けた最終試作"]
    G5 --- D6["20XX　G5<br/>正式モデル<br/>OSHWとして設計データを公開"]

    classDef prototype fill:#3278c8,stroke:#3278c8,color:#ffffff,stroke-width:3px
    classDef official fill:#a92b2b,stroke:#a92b2b,color:#ffffff,stroke-width:3px
    classDef description fill:#ffffff,stroke:#ffffff,color:#111111

    class T1,T2,T3,T4,T5 prototype
    class G5 official
    class D1,D2,D3,D4,D5,D6 description

    linkStyle 0,1,2,3,4 stroke:#777777,stroke-width:5px
    linkStyle 5,6,7,8,9,10 stroke:#cccccc,stroke-width:1px
```
