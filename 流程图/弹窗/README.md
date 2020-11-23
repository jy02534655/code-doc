<!-- toc -->
# 弹窗流程图
```mermaid
graph TD
    K(mixinDialogParent) --> | 混入 | A
    A(弹窗父容器)

    A --> | mixinDialogParent | C
    C(setDialogHidden) --> | mixinViewDialog | P
    P(setHidden) --> | 显示/隐藏 | Z

    A --> | mixinDialogParent | E
    E(getDialogValue) --> | mixinViewDialog | R
    R(getValue) --> | 获取值 | Z

    A --> | mixinDialogParent | D
    D(setDialogValue) --> | mixinViewDialog | Q
    Q(setValue) --> | 设置值 | Z

    Z(弹窗)
    L --> | 混入 | Z
    L(mixinViewDialog)

    Z --> | mixinViewDialog | S
    S(onDialogClose) --> | 触发事件 | F
    F(closeDialog) --> | 抛出事件 | C

    classDef view fill:#f9f,stroke:#333;
    class A,Z view;

    classDef mix fill:#00FF00,stroke:#333;
    class K,L mix;
```