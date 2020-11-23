<!-- toc -->
# 选项卡流程图
```mermaid
graph TD
    K(mixinTabView) --> | 混入 | A
    A(普通菜单页)

    A --> | go | C
    C(视图核心模块) --> | 跳转 | Z

    A --> | mixinTabView | D
    D(isUp ) --> | vuex-getter | E
    E(监听处理)

    Z(目标选项卡页)
    L --> | 混入 | Z
    L(mixinTabPage)

    Z --> | mixinTabPage | S
    S(closeTab) --> | 视图核心模块 | B
    B(mixinTabView) --> | 监听处理 | A

    classDef view fill:#f9f,stroke:#333;
    class A,Z view;

    classDef mix fill:#00FF00,stroke:#333;
    class K,L mix;
```