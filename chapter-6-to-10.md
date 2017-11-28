# 6.如何通过 IObjectPK 获取实体对象

&emsp;&emsp;`IObjectPK`是一个表示实体对象id的对象，在日常开发工作中，经常需要通过它来获取实体对象。以下是通过`IObjectPK`获取实体对象代码的模版：

```Java
// 此处在后台调用上下文对象 ctx
// com.kingdee.bos.Context ctx = SysContext.getSysContext();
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
# 8.BOTP自定义公式解决方案

_注意：只适用于EASBOS530或以上版本_

## &emsp;业务场景

&emsp;&emsp;运行时BOTP的公式平台提供的函数较少，如果要实现比较复杂的逻辑，譬如通过物料编码从其他单据取出对应数量，运行时的公式平台就显得捉襟见肘了。对于客户开发的单据，可以通过写代码实现。但是对于标准产品的单据，如果反编译代码，则升级时相当麻烦。而自定义公式方案正是为了解决此难题而生。它可以通过写代码在BOTP公式平台挂上自定义的公式，公式内容由程序员自由决定，而不会受升级影响。

## &emsp;原理 （_业务人员只需重点关注步骤3、4、5_）
1. 在BOS自定义一个类，实现`com.kingdee.bos.service.formula.api.IFormulaFunctions`接口。该类必须位于`com.kingdee.bos.service.formula.api`包下面，因为要引用此包里的非公共类。类的定义参考如下：

```Java
package com.kingdee.bos.service.formula.api;
import java.util.Iterator;
import java.util.List;
import java.util.Vector;
import com.kingdee.bos.kscript.KScriptException;
/**
 * BOTP自定义公式demo
 * @author Yang Yihao. Just call me House.
 * @date since 2007-9-6
 * @Email: dejavu.house@gmail.com
 */
public class CustomBTPFunctionDemo implements IFormulaFunctions
{
    //用于存放公式的变量
    private static Vector funcInfos;
    
    static
    {
        // 加载类时定义自定义公式
        funcInfos = new Vector();
        // FuncInfo()的第一个参数是公式名，
        // 第二个参数是公式所在的分类（可随便取名），
        // 第三个参数是公式的描述信息（在BOTP公式平台显示）
        funcInfos.add(new FuncInfo(" __helloLiuXun__ ", "HelloWorld",
            "Wish the Telecom project would complete soon.")); 
    }    
    /**
     * 运行时BOTP公式平台加载自定义公式时，就是从该返回值里取公式的名称的
     * @author Yang Yihao. Just call me House.
     * @date since 2007-9-6
     * @Email: dejavu.house@gmail.com
     * @return 所有自定义公式的名称
     */
    public String[] getAllFuncNames()
    {
        String as[] = new String[funcInfos.size()];
        for(int i = 0; i < funcInfos.size(); i++)
            as[i] = ((FuncInfo)funcInfos.get(i)).funcName;
        return as;
    }
    /**
     * 运行时BOTP公式平台加载自定义公式时，就是从该返回值里取公式的分类的（看运
行时的界面就很好理解）
     * @author Yang Yihao. Just call me House.
     * @date since 2007-9-6
     * @Email: dejavu.house@gmail.com
     * @param s
     * @return
     */
    public String getFuncCategory(String s)
    {
        if(s == null)
            return null;
        for(int i = 0; i < funcInfos.size(); i++)
            if(s.equals(((FuncInfo)funcInfos.get(i)).funcName))
                return ((FuncInfo)funcInfos.get(i)).funcCategory;
        return null;
    }
    /**
     * 获取公式的描述
     * @author Yang Yihao. Just call me House.
     * @date since 2007-9-6
     * @Email: dejavu.house@gmail.com
     * @param s
     * @return
     */
    public String getFuncDesc(String s)    {
        if(s == null)
            return null;
        for(int i = 0; i < funcInfos.size(); i++)
            if(s.equals(((FuncInfo)funcInfos.get(i)).funcName))
                return ((FuncInfo)funcInfos.get(i)).funcDesc;
        return null;
    }
    public boolean existFunction(String s)
    {
        if(s == null)
            return false;
        for(int i = 0; i < funcInfos.size(); i++)
            if(s.equals(((FuncInfo)funcInfos.get(i)).funcName))
                return true;
        return false;
    }
    /**
     * 运行公式时调用此方法，公式的具体逻辑就写在这里
     * @author Yang Yihao. Just call me House.
     * @date since 2007-9-6
     * @Email: dejavu.house@gmail.com
     * @param func 公式名称
     * @param paramList 公式的参数
     * @return 公式结果
     * @throws KScriptException
     */
    public Object evalFunction(String func, List paramList) throws KScriptException
    {
        // 判断用户是选了哪个公式
        if(func != null && func.equals("helloLiuXun"))
        {
            // 这里可以写满足各式各样需求的代码
            if(paramList != null && paramList.size() > 0)
            {
                StringBuffer sb = new StringBuffer(10);
                for(Iterator iter = paramList.iterator(); iter.hasNext();)
                {
                    sb.append(iter.next()).append(",");
                }
                return sb.toString();           
            }
            else
                return "Congratulations";
        }
        return "TheEnd";
    }
}

```
2. 在BOTP目标单据的实体（entity）上加上扩展属性“billFormulaClass”，属性值设为第1步创建的类的全名（含包名）。此`扩展属性`要在`表头实体`的`基础信息`页签中添加，表体实体是不存在`billFormulaClass`这个扩展属性的。

3. 运行时，在BOTP规则设置的“公式平台”&gt;“公式元素”&gt;“函数”页签里可以看到自定义的函数。比如上文提及的`helloLiuXun()`就是自定义公式。
