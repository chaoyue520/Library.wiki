`Git` 常用命令包括：

#### 1. 首次提交

      echo "# Test" >> README.md
      git init
      git add README.md
      git commit -m "first commit"
      git remote add origin https://github.com/xxx.git
      git push -u origin master

#### 1. 后续逐次提交

      git add xxx
      git commit -m "first commit"
      git push -u origin master

#### 3. 只删除版本库文件
  
      git rm --cached filename
      git commit -m "hehe"
      git push origin

#### 4. 删除版本库文件和本地文件
  
      git rm xxx
      git commit -m "hehe"
      git push origin

#### 3. 常用命令汇总

* 帮忙文档：git help
* 上传所有修改过的项目：git add . 
* 同时删除版本库文件和本地文件：git rm xxx
* 只删除版本库中的文件：git rm xxx --cached

