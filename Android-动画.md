Android 动画
-----------
Android 动画之AlphaAnimation应用详解
http://www.jb51.net/article/32337.htm
android中提供了4中动画： 
AlphaAnimation 透明度动画效果 
ScaleAnimation 缩放动画效果 
TranslateAnimation 位移动画效果 
RotateAnimation 旋转动画效果  

Android 动画之TranslateAnimation应用详解
http://www.jb51.net/article/32339.htm

Android 动画之ScaleAnimation应用详解
http://www.jb51.net/article/32340.htm

Android 动画之RotateAnimation应用详解
http://www.jb51.net/article/32341.htm

Android 动画 - AlphaAnimation渐变动画
http://blog.csdn.net/shibin1990_/article/details/51602498
创建AlphaAnimation有两种方式
1.XML文件+Java代码
文件目录：res/anim/alpha.xml
<?xml version="1.0" encoding="utf-8"?>
<alpha xmlns:android="http://schemas.android.com/apk/res/android"
      android:duration="3000"
      android:fillAfter="true"
      android:fillBefore="false"
      android:fromAlpha="1.0"
      android:interpolator="@android:anim/linear_interpolator"
      android:repeatCount="-1"
      android:repeatMode="restart"
      android:startOffset="2000"
      android:toAlpha="0.3"/>

•android:duration：动画持续的时长，单位是毫秒 
•android:fillAfter：动画结束之后是否保持动画的最终状态；true，表示保持动画的最终状态 
•android:fillBefore：动画结束之后是否保持动画开始前的状态；true，表示恢复到动画开始前的状态 
•android:fromAlpha：动画开始的透明度，取值0.0~1.0，0.0表示完全透明，1.0表示保持原有状态不变 
•android:interpolator：动画插值器。是实现动画不规则运动的一种方式，后面讲到 
•android:repeatCount：动画重复的次数。指定动画重复播放的次数，如果你需要无限循环播放，请填写一个小于0的数值，我一般写-1
•android:repeatMode：动画重复的Mode，有reverse和restart两种，效果看后面 
•android:startOffset：动画播放延迟时长，就是调用start之后延迟多少时间播放动画 
•android:toAlpha：动画最终的透明度，取值和android:fromAlpha一样

Java代码加载XML文件动画

Toast.makeText(XmlViewAnimationActivity.this, "startAnimation", Toast.LENGTH_SHORT).show();
     AlphaAnimation alphaAnimation = (AlphaAnimation) AnimationUtils.loadAnimation(XmlViewAnimationActivity.this, R.anim.alpha);
     mIvImg.startAnimation(alphaAnimation);


2.Java代码方式：
public void startAlphaAnimation(){
        /**
         * @param fromAlpha 开始的透明度，取值是0.0f~1.0f，0.0f表示完全透明， 1.0f表示和原来一样
         * @param toAlpha 结束的透明度，同上
         */
        AlphaAnimation alphaAnimation = new AlphaAnimation(1.0f, 0.2f);
        //设置动画持续时长
        alphaAnimation.setDuration(3000);
        //设置动画结束之后的状态是否是动画的最终状态，true，表示是保持动画结束时的最终状态
        alphaAnimation.setFillAfter(true);
        //设置动画结束之后的状态是否是动画开始时的状态，true，表示是保持动画开始时的状态
        alphaAnimation.setFillBefore(true);
        //设置动画的重复模式：反转REVERSE和重新开始RESTART
        alphaAnimation.setRepeatMode(AlphaAnimation.REVERSE);
        //设置动画播放次数
        alphaAnimation.setRepeatCount(AlphaAnimation.INFINITE);
        //开始动画
        mIvImg.startAnimation(alphaAnimation);
        //清除动画
        mIvImg.clearAnimation();
        //同样cancel()也能取消掉动画
        alphaAnimation.cancel();
   }