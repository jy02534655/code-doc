<!-- toc -->
# 弹窗表单流程图
弹窗表单流程包含[弹窗流程](../弹窗流程/README.md)
```mermaid
graph TD
    A(弹窗表单父容器)
    K(mixinDialogFormParent) --> | 混入 | A
    M(mixinDialogParent) --> | 混入 | K

    A --> | mixinDialogFormParent | P
    P(onAddClick) --> | 新增 | Z

    A --> | mixinDialogFormParent | E
    E(showWin) --> | 编辑 | Z

    A --> | mixinDialogFormParent | Q
    Q(showInfo) --> | 详情 | Z

    Z(弹窗表单)
    L(mixinDialogForm) --> | 混入 | Z
    N(mixinViewDialog) --> | 混入 | L
    O(mixinViewForm) --> | 混入 | L

    Z --> | mixinViewDialog | S
    S(onSubmit) --> | 提交数据成功,抛出事件 | F
    F(submitSuccess) --> | mixinDialogFormParent | C
    C(onSubmitSuccess) --> | 处理 | A
    
    classDef view fill:#f9f,stroke:#333;
    class A,Z view;

    classDef mix fill:#00FF00,stroke:#333;
    class K,M,L,N,O mix;
```