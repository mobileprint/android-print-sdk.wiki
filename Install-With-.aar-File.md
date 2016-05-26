1. Download [hpprint.aar](https://github.com/mobileprint/android-print-sdk/raw/master/hpprint.aar)
2. Put the hpprint.aar in "YourAppFolder/app/libs/". (Create the libs folder if it does not already exist)
3. Then, include the project, and it's dependencies, in the dependencies section of your build.gradle file (Located in the app directory of your source code):

        dependencies {
            compile(name: 'hpprint', ext: 'aar')
            compile 'com.android.support:appcompat-v7:22.2.1'
            compile 'com.mcxiaoke.volley:library:1.0.6'
        }
        repositories {
            flatDir{
                dirs 'libs'
            }
        }
