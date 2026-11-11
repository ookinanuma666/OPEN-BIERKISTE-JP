## Development History

```mermaid
flowchart TB

    Y1(("T1"))
    Y2(("T2"))
    Y3(("T3"))
    Y4(("T4"))
    Y5(("T5"))
    Y6(("G5"))

    Y1 --> Y2
    Y2 --> Y3
    Y3 --> Y4
    Y4 --> Y5
    Y5 --> Y6

    Y1 --- D1["20XX　T1<br/>最初の試作車両<br/>基本構造の検証"]
    Y2 --- D2["20XX　T2<br/>第2次試作車両<br/>フレーム・操舵系を改良"]
    Y3 --- D3["20XX　T3<br/>第3次試作車両<br/>駆動系を変更"]
    Y4 --- D4["20XX　T4<br/>第4次試作車両<br/>車体・電装系を再設計"]
    Y5 --- D5["20XX　T5<br/>G5につながる試作車両<br/>最終構成を検証"]
    Y6 --- D6["20XX　G5<br/>正式モデル<br/>設計データをOSHWとして公開"]

    classDef point fill:#a92b2b,stroke:#a92b2b,color:white,stroke-width:3px;
    classDef description fill:#ffffff,stroke:#ffffff,color:#111,text-align:left;
    classDef official fill:#a92b2b,stroke:#7d2020,color:white,stroke-width:4px;

    class Y1,Y2,Y3,Y4,Y5 point;
    class Y6 official;
    class D1,D2,D3,D4,D5,D6 description;

    linkStyle 0,1,2,3,4 stroke:#a92b2b,stroke-width:6px;
    linkStyle 5,6,7,8,9,10 stroke:#999999,stroke-width:1px;
```
