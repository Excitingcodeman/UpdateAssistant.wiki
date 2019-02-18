# 引入方法
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

在项目的build文件里添加
	dependencies {
	        implementation 'com.github.Excitingcodeman:UpdateAssistant:Tag'
	}

# 主要调用方法
1、DownLoadTools updateTools=new DownLoadTools（downloadUrl, activity）；
展示你自己自定义的更新对话框，下载调用 updateTools.downLoad();

2、DownLoadTools updateTools = new DownLoadTools.Builder(downloadUrl, activity)
                    .setForceUpdate(”是否强升“)
                    .setDescMsg(”更新内容“)
                    .setTitleMsg(”更新标题“)
                    .builder();
            updateTools.showDialog();
使用默认的更新对话框；



