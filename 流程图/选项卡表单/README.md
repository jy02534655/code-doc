<!-- toc -->
# 选项卡表单流程图
选项卡表单流程包含[选项卡流程](../选项卡/README.md)
```mermaid
graph TD
    K(mixinTabView) --> | 混入 | A
    A(普通菜单页)

    A --> | mixinTabForm | F
    F(created/beforeRouteEnter) --> | 监听处理 | G
    G(loadParams) --> | 处理数据 | H
    H(setDataAndLoad) --> | 缓存数据 | J
    J(addInit/editInit) --> | 新增/编辑逻辑 | Z

    A --> | mixinTabView | D
    D(isUp ) --> | vuex-getter | E
    E(监听处理)

    Z(目标选项卡页)
    L(mixinTabForm) --> | 混入 | Z
    M(mixinViewForm) --> | 混入 | L
    N(mixinTabPage) --> | 混入 | L

    Z --> | mixinTabPage | S
    S(onSubmit) --> | 提交数据 | T
    T(closeTab) --> | 关闭选项卡 | A

    classDef view fill:#f9f,stroke:#333;
    class A,Z view;

    classDef mix fill:#00FF00,stroke:#333;
    class L,M,N mix;
```