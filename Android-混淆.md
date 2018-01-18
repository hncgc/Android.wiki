[Android 混淆查缺补漏](http://www.sohu.com/a/217384047_611601)  

[5分钟搞定android混淆](https://www.jianshu.com/p/f3455ecaa56e)  

[Android混淆从入门到精通](https://www.jianshu.com/p/7436a1a32891)  

Android Studio自身集成Java语言的ProGuard作为压缩，优化和混淆工具，配合Gradle构建工具使用很简单，只需要在工程应用目录的gradle文件中设置minifyEnabled为true即可。然后我们就可以到proguard-rules.pro文件中加入我们的混淆规则了。

    android {
        ...
        buildTypes {
            release {
                minifyEnabled true
                proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
            }
        }
    }


