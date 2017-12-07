百度地图
========
百度地图文档
http://lbsyun.baidu.com/index.php?title=androidsdk
Android 定位SDK
http://lbsyun.baidu.com/index.php?title=android-locsdk
类参考
http://wiki.lbsyun.baidu.com/cms/androidsdk/doc/v4_2_0/index.html
http://wiki.lbsyun.baidu.com/cms/androidsdk/doc/v4_5_2/index.html
http://developer.baidu.com/map/android_refer/index.html?overview-summary.html

Android 百度定位获得当前具体位置
http://www.2cto.com/kf/201501/373620.html

Android百度地图默认位置中心点设置
http://blog.csdn.net/xyy410874116/article/details/32094157

android 百度地图系列之地图初始化及定位
http://blog.csdn.net/jing__jie/article/details/51791209

地图篇之百度地图各种自定义需求   
http://blog.csdn.net/hexingen/article/details/51838399

百度定位
http://blog.csdn.net/lwcshh/article/details/51555764

Android百度地图开发（一）之初体验   
http://blog.csdn.net/crazy1235/article/details/42614603

百度地图开发（二）之添加覆盖物 + 地理编码和反地理编码
http://blog.csdn.net/crazy1235/article/details/43377545

百度地图开发（三）之地图控制 + 定位   
http://blog.csdn.net/crazy1235/article/details/43898451

Android百度地图开发的一些坑
http://www.jianshu.com/p/f14c7736f479

Android百度地图（一）如何集成到项目中
http://blog.csdn.net/xyzz609/article/details/51943556

Android 百度地图开发（三）--- 实现比例尺功能和替换自带的缩放组件
http://blog.csdn.net/xiaanming/article/details/11821523

Github项目解析（十四）-->快速实现自定义地图聚合操作
http://blog.csdn.net/qq_23547831/article/details/52063010

百度地图onReceiveLocation重复调用 
http://bbs.csdn.net/topics/392183418

百度地图无法定位，即无法调用onReceiveLocation
http://blog.csdn.net/rongwenbin/article/details/47395563

百度地图SDK 踩坑之旅------百度定位OnReceiveLocation没回调，什么都没有。
http://blog.csdn.net/caidi1988314/article/details/73136622

点标记
添加Marker
点聚合功能 baidumapsdk.demo.map.MarkerClusterDemo
点聚合功能
自v3.6.0版本起，新增点聚合功能，可通过缩小地图层级，将定义范围内的多个标注点，聚合显示成一个标注点，并在MarkerClusterDemo中开放源码，方便开发者自行修改。
http://lbsyun.baidu.com/index.php?title=androidsdk/guide/render-map/point

简析百度地图点聚合功能----ClusterManager类
http://blog.csdn.net/javine/article/details/50186023

Android：百度地图 点聚合功能
http://blog.csdn.net/u010635353/article/details/52386097

Android百度地图点聚合功能
http://blog.csdn.net/aconghui/article/details/50958715

android项目中实现百度地图中点聚合功能   
http://blog.csdn.net/ynxdb2002/article/details/51786246

Android_百度地图，点聚合功能，点击事件&&设置聚合数字的背景颜色
http://blog.csdn.net/fangjingjingll/article/details/51984257

细读百度地图点聚合源码（上）
http://blog.csdn.net/javine/article/details/51195014
https://github.com/javinekuang/MarkerClusterBaiduMap

细读百度地图点聚合源码(下)---Renderer类解析
http://blog.csdn.net/javine/article/details/51234279

百度地图开发之点聚合功能
http://blog.csdn.net/shaoyezhangliwei/article/details/60959852

百度地图API开发：大量坐标点进行分组聚合
http://blog.csdn.net/guoweish/article/details/47418953
http://guoweish.github.io/raw-map-baidu.html

百度地图示例：网页版
http://developer.baidu.com/map/jsdemo.htm#a1_2

百度地图如何查看经纬度
https://jingyan.baidu.com/article/7e440953d180732fc0e2ef91.html

百度地图 v3.5搜索功能，和地图缩放按钮更改样式
http://blog.csdn.net/sinat_23134455/article/details/48136859

Android 百度最新地图隐藏 放大缩小按钮、指南针、缩放比例的方法   
http://blog.csdn.net/panyingdao/article/details/52200100

            // 隐藏缩放控件
            int childCount = mMapView.getChildCount();
            View zoom = null;
            for (int i = 0; i < childCount; i++) {
                View child = mMapView.getChildAt(i);
                if (child instanceof ZoomControls) {
                    zoom = child;
                    break;
                }
            }
            zoom.setVisibility(View.GONE);

            // 隐藏比例尺控件
            int count = mMapView.getChildCount();
            View scale = null;
            for (int i = 0; i < count; i++) {
                View child = mMapView.getChildAt(i);
                if (child instanceof ZoomControls) {
                    scale = child;
                    break;
                 }
            }
            scale.setVisibility(View.GONE);

            // 隐藏指南针
            mUiSettings = mBaiduMap.getUiSettings();
            mUiSettings.setCompassEnabled(true);

            // 删除百度地图logo
            mMapView.removeViewAt(1);


