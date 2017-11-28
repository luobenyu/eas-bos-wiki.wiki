# 6.如何通过 IObjectPK 获取实体对象

&emsp;&emsp;`IObjectPK`是一个表示实体对象id的对象，在日常开发工作中，经常需要通过它来获取实体对象。以下是通过`IObjectPK`获取实体对象代码的模版：

```Java
// ctx 是后台的 Context 对象
// SysContext ctx = SysContext.getSysContext();
IXxxInfo iXxxInfo = XxxFactory.getLocalInstance(ctx);
XxxInfo info = iXxxInfo.getXxxInfo(pk);
// 以下示例，通过IObjectPK获取成本对象实体：CostObjectInfo
ICostObject  iCostInfo = CostObjectFactory.getLocalInstance(ctx);
CostObjectInfo coi = iCostInfo.getCostObjectInfo(pk);

```
# 7.如何通过实体对象的id获取实体对象

```Java
// 通过应收单的id号，获取应收单表体实体
String entityID = "dsfarlewkrjewrojafad";
IObjectPK opk = new ObjectUuidPK(entityID);
OtherBillentryInfo obi = OtherBillentryFactory
    .getRemoteInstance()
    .getOtherBillentryInfo(opk);
```