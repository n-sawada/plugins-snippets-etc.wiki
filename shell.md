### 処理内容
##### ・プロジェクトファイルパスワード付zip分割
##### ・分割zip解凍結合
##### ・結合したファイルのビルド

```
#!/bin/bash
set -e

CURRENT=`dirname $0`
SPLIT="./Split"
ChecBuild="../CheckBuild"
script_dir_path=$(cd $(dirname $0) && pwd)
#APPS="/Applications/MacZip4Win.app"

echo "TESTSTART"
echo $0
echo `dirname $0`
echo `basename $0`
echo $script_dir_path
echo "TESTEND"
cd $CURRENT
#zip -r "$1" $1
ditto -c -k --sequesterRsrc --keepParent $1  "$1".zip

ZIPFILE=`ls *.zip`

mkdir $SPLIT

split -b 2m $ZIPFILE $SPLIT/Sample

SPLITFILES=$(ls -R $SPLIT)
SPLITFILESCOUNT=$(ls -R $SPLIT | wc -l)

FILESARRAY=""

cd $SPLIT
for file in $SPLITFILES; do
        FILESARRAY="$FILESARRAY""${file} "
done

echo $FILESARRAY
echo `pwd`
echo `ls -R *.zip | wc -l`
echo $SPLITFILESCOUNT

open -a MacZip4Win $SPLITFILES

while [ $SPLITFILESCOUNT -ne `ls -R *.zip | wc -l` ]
do
    echo "Splitting..."
    sleep 1
done

echo "YES"

ls | grep -v 'zip' | xargs rm -f

echo $script_dir_path"/CheckBuild"

# mkdir ../CheckBuild | chmod 777 $script_dir_path"/CheckBuild"
mkdir ../CheckBuild

echo $CURRENT"/CheckBuild"
echo `pwd`

#なぜかxargsだと、コピーできない
#cd $SPLIT
#s | xargs -0 -J% cp -p % ../CheckBuild

ZIPFILES=$(ls -R)
for file in $ZIPFILES; do
    cp -p $file ../CheckBuild
done

echo "NO"

cd $ChecBuild

echo "PWD"
echo `pwd`
echo $script_dir_path"/CheckBuild"

echo "PWD_END"

for zipfile in `ls -R`;
do
    echo "Unzipping..."
    # unzip -P "test" $script_dir_path/"/CheckBuild"/$zipfile -d $script_dir_path"/CheckBuild"
    unzip -P "test" $zipfile -d ../CheckBuild
    echo "OK"
done

echo "jagger"


ls | grep -v 'zip' | xargs -J% cat >> TestApp.zip

unzip TestApp.zip
cd TabletPortalApp

echo `pwd`
echo "TORI"
xcodebuild -scheme {AppName} build

echo "Build OK?"


# 

#exit 0
```
