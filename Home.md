# coding=utf-8
from abaqus import *
from abaqusConstants import *
from textRepr import *
#读取指定路径积分点应力值
o=session.odbs[session.odbs.keys()[-1]]
session.viewports['Viewport: 1'].setValues(displayedObject=o)
pth=session.paths['Path-1']
pth_data=pth.expression[0][1]    
print len(pth_data)#获得指定路径单元数量
elements_labels=[]
for i in range(len(pth_data)):
    elements_labels.append(pth_data[i][0])

print elements_labels#输出该路径上单元编号(沿路径顺序)
f=o.steps['Step-3'].frames[-1]
fop=f.fieldOutputs
prettyPrint(fop)
fs=fop['S']#获得整体模型应力输出结果
inst=o.rootAssembly.instances['TFE-U-1']
ele_value=[]
for i in range(len(elements_labels)):
    ele=inst.getElementFromLabel(label=elements_labels[i])#通过单元编号选择单元(与前处理选择存在差异)
    fs_ele=fs.getSubset(region=ele)
    ele_value_every=[fs_ele.values[0].mises,fs_ele.values[0].maxPrincipal,fs_ele.values[0].midPrincipal,
    fs_ele.values[0].minPrincipal,fs_ele.values[0].elementLabel,fs_ele.values[0].position,fs_ele.values[0].integrationPoint]
    ele_value.append(ele_value_every) 

ele_value_mises=[];ele_value_maxPrincipal=[];ele_value_midPrincipal=[];ele_value_minPrincipal=[];ele_value_elementLabel=[]
ele_value_position=[];ele_value_integrationPoint=[]
for i in range(len(elements_labels)):
    ele_value_mises.append(ele_value[i][0])
    ele_value_maxPrincipal.append(ele_value[i][1])
    ele_value_midPrincipal.append(ele_value[i][2])
    ele_value_minPrincipal.append(ele_value[i][3])
    ele_value_elementLabel.append(ele_value[i][4])
    ele_value_position.append(ele_value[i][5])
    ele_value_integrationPoint.append(ele_value[i][6])

print ele_value_mises#mises应力输出
print ele_value_maxPrincipal#maxPrincipal应力输出
print ele_value_midPrincipal#midPrincipal应力输出
print ele_value_minPrincipal#minPrincipal应力输出
print ele_value_elementLabel#单元编号输出
print ele_value_position#输出应力值位置(积分点or节点)
print ele_value_integrationPoint#输出积分点个数

#曲线显示
from odbAccess import *
import visualization
f1=o.steps['Step-3'].frames
step_label=o.steps.keys().index('Step-3')
frame_label=len(f1)-1
#路径上节点应力值曲线显示(自行选择一种应力显示，默认为mises)
session.viewports['Viewport: 1'].odbDisplay.setFrame(step=step_label, frame=frame_label)#指定分析步和帧
path_data=session.XYDataFromPath(name='path-node', path=pth, includeIntersections=False,
    projectOntoMesh=False, pathStyle=PATH_POINTS, numIntervals=10, 
    projectionTolerance=0, shape=DEFORMED, labelType=TRUE_DISTANCE, 
    removeDuplicateXYPairs=True, includeAllElements=False)#

path_plot=session.XYPlot(name='path-node1')#创建xyplot
chartName=path_plot.charts.keys()[0]
chart=path_plot.charts[chartName]
c1=session.Curve(xyData=path_data)
chart.setValues(curvesToPlot=(c1, ), )
session.viewports['Viewport: 1'].setValues(displayedObject=path_plot)#显示曲线
##路径上积分点应力值曲线显示
print path_data
mises_plot=[];maxPrincipal_plot=[];midPrincipal_plot=[];minPrincipal_plot=[]#获得各类曲线的x、y数据
for i in range(len(elements_labels)):
    mises_plot.append((path_data[i][0],ele_value_mises[i]))
    maxPrincipal_plot.append((path_data[i][0],ele_value_maxPrincipal[i]))
    midPrincipal_plot.append((path_data[i][0],ele_value_midPrincipal[i]))
    minPrincipal_plot.append((path_data[i][0],ele_value_minPrincipal[i]))

print mises_plot
print maxPrincipal_plot
print midPrincipal_plot
print minPrincipal_plot
plot_value=[mises_plot,maxPrincipal_plot,midPrincipal_plot,minPrincipal_plot]
plot_name=['mises_plot','maxPrincipal_plot','midPrincipal_plot','minPrincipal_plot']
for i in range(len(plot_name)):
    path_data=session.XYData(data=plot_value[i],name=plot_name[i],)
    path_plot=session.XYPlot(name=plot_name[i])#创建xyplot
    chartName=path_plot.charts.keys()[0]
    chart=path_plot.charts[chartName]
    c1=session.Curve(xyData=path_data)
    chart.setValues(curvesToPlot=(c1, ), )
    session.viewports['Viewport: 1'].setValues(displayedObject=path_plot)#显示曲线
