This page is here to document how to Deploy a Qt Qml App on Github using Travis and AppVeyor.

I was searching the Internet looking for solutions to Qt and Qml, and found and article, still cannot remember where, but it had a link to [mini-qml](https://github.com/patrickelectric/mini-qml) and this guy has many Repos on Github https://github.com/patrickelectric

First, you must have a project that compiles and runs, for this article, I will assume you have Forked this project by hitting the Fork button while being logged into your Github account, this will give you all the code you need to convert this into your application, I assume you will want to make your own application if you are reading this, or just learn to deploy your own version of it, so I will explain what you need to do to own this App as your own.

The Reason to Fork a project is to help with that project, so we will not actually be modifying the Fork, instead, we will create a new app, that will be your app, so create a new project or use an existing project. I will show you how to make improvements to the Fork, in another page, for now, I will explain how to get your app ready to deploy.

We have other work to do before creating accounts, but I want to walk you through the process first, so you know why we need to make these changes to your project. You must be logged into Github, then go to https://travis-ci.org/ and create an account, then add your Repository to it, not the Fork, we will only be using it to copy code, we Fork it so that code does not change, as it might on my site, you can sync them to do updates, but its easier to deal with changes on your own schedule, if actively working on a Fork, you would update it all the time, but the files we need do not change much. Travis has a Dashboard after you add your Github Repo to it, it will try to find your .travis.yml file, and we must copy that, and make a few changes to it before we add our Repo to it.

I will add comments using #, but you do not want any comments in your Yaml file, Travis might not run, they are legal, but the parser does not always like them. I will try to explain what the code is doing, and what you need to change to use it for your own project.

Travis has an Explore that is used to validate your yaml file.
https://config.travis-ci.com/explore

After we define our Travis Yaml file, we can publish it, then go into Setting, this is found in the Dashboard, or Build section, with a box with 3 horizontal lines, click on it, and under Setting, you will find an area that has Environment variables and you need to define the following:

1. GITHUB_TOKEN <0123456789> Under your Github account go to Settings, [Developers](https://github.com/settings/tokens), under Personal access tokens, create one giving it a name like travis-appveyor or something, we will use this for Travis and AppVeyor.
2. GITHUB_USERNAME this is in the URL to your Github, mine is Light-Wizzard, and Capital Letters matter.
3. GITHUB_EMAIL is the email address you use with your git commands, as is the above.
4. REPO_SLUG is a combination of the user name and project, mine is Light-Wizzard/galaxy-calculator
5. BIN this is the name of the Executable, and it must be the same as the Project for this script to work.
6. QTV qt512 and you might want the latest, but stick to the last Ubuntu LTS
7. QT_WASM_VER 5.13_latest and again, this is the minimum version for this project, and not the latest

You need to read the comments, and do not try to use this without cleaning the comments first.

```yaml
# The Explorer will tell you things are deprecated, I delete those, and it did not work, so ignore deprecated for now.
sudo: false
# the Language for Qt Qml is cpp
language: cpp
# I will only explain a continuous builds, so we will only use the Master and create another branch
# Note: In your project main page: /user-name/project, you will see a button that says Release: Master, 
# next to new pull request, click the down arrow, type in gh-pages, 
# see creating Github Repositories if you have a problem creating this branch.
branches:
  only:
    - master
jobs:
  include:
    # we need to run the oldest Ubuntu LTS which is 16.06 Xenial
    - os: linux
      dist: xenial
      sudo: require
      addons:
        apt:
          sources:
            # we need the toolchain
            - sourceline: ppa:ubuntu-toolchain-r/test
            # we need Qt version I might update this to a Env Var 
            # currently, I requested 13, waiting for 5.14.4
            - sourceline: ppa:beineri/opt-qt-5.12.6-xenial
          packages:
            - g++-7
            - git
      env:
       # this variable is used below to enable this feature
        - APPIMAGE="true"
        - MATRIX_EVAL="CC=gcc-7 && CXX=g++-7"
    - os: linux
      dist: xenial
      sudo: require
      services: docker
      env: WEBASM="true"
    - os: osx
      osx_image: xcode11.0
      compiler: clang
      env:
        - DMG="true"
        - MATRIX_EVAL="COMPILER=clang++"
        
before_install:
    - if [ -z "${GITHUB_TOKEN}" ]; then 
        export GITHUB_TOKEN="${github_token}";
      fi
    - if [ -z "${GITHUB_USERNAME}" ]; then 
        export GITHUB_USERNAME=YOUR_GITHUB_USERNAME;
      fi
    - if [ -z "${GITHUB_EMAIL}" ]; then 
        export GITHUB_EMAIL="YOUR_GITHUB_EMAIL_ADDRESS";
      fi
    - if [ -z "${REPO_SLUG}" ]; then 
        export REPO_SLUG="Light-Wizzard/galaxy-calculator";
      fi
    - if [ -z "${BIN}" ]; then 
        export BIN="YOUR_EXECUTABLE_NAME";
      fi
    - if [ -z "${QTV}" ]; then 
        export QTV="qt512";
      fi
    - if [ -z "${QT_WASM_VER}" ]; then 
        export QT_WASM_VER="5.13_latest";
      fi
        
install:
    - if [ ! -z "${APPIMAGE}" ]; then 
        sudo apt update -qq; 
        echo "Install qt libraries for Linux";
        sudo apt install build-essential ${QTV}base ${QTV}quickcontrols ${QTV}quickcontrols2 
                                ${QTV}graphicaleffects ${QTV}svg ${QTV}scxml libgl1-mesa-dev; 
        export ARTIFACT="${BIN}*.AppImage";
        export ARTIFACT_ZSYNC="${BIN}*.AppImage.zsync";
      fi
    - if [ ! -z "${DMG}" ]; then 
        echo "Download last version of Qt with brew for Mac";
        brew update > /dev/null; 
        brew install qt5; 
        chmod -R 755 /usr/local/opt/qt5/*; 
        export QTDIR="/usr/local/opt/qt5"; export PATH="${QTDIR}/bin:$PATH"; 
        export ARTIFACT="${BIN}*.dmg"; 
      fi
      
script:
    - eval "${MATRIX_EVAL}"
    - if [ ! -z "${APPIMAGE}" ]; then
        echo "Load Qt env Make Linux AppImage in /home/travis/build/[secure]/${BIN}";
        source /opt/qt*/bin/qt*-env.sh;
        echo "Build project";
        mkdir build && cd build;
        qmake ..;
        make;
        echo "Create deploy folder=/home/travis/build/[secure]/${BIN}/build/deploy/build/deploy";
        mkdir deploy;
        cp "../deploy/${BIN}.png" deploy/;
        cp "../deploy/${BIN}.desktop" deploy/; 
        mv "$BIN" deploy/; 
        echo "Donwload and run linuxdeployqt continuous..."; 
        wget -c "https://github.com/probonopd/linuxdeployqt/releases/download/continuous/linuxdeployqt-continuous-x86_64.AppImage";
        chmod a+x linuxdeployqt*.AppImage;
        unset QTDIR; unset QT_PLUGIN_PATH ; unset LD_LIBRARY_PATH;
        mkdir -p deploy/usr/share/doc/libc6/;
        cp /usr/share/doc/libc6/copyright deploy/usr/share/doc/libc6/copyright;
        ./linuxdeployqt*.AppImage "deploy/${BIN}.desktop" -bundle-non-qt-libs 
          -extra-plugins=iconengines,imageformats -verbose=2 -qmldir=../qml -appimage; 
        mv Galaxy-Calculator-*.AppImage "${BIN}.AppImage"; 
        mv Galaxy-Calculator-*.AppImage.zsync "${BIN}.AppImage.zsync"; 
      fi
    - if [ ! -z "${DMG}" ]; then
        echo "Build project for Mac in /home/travis/build/[secure]/${BIN}";
        mkdir build && cd build;
        qmake ..;
        make;
        echo "Run macdeployqt";
        macdeployqt "${BIN}.app/" -qmldir=../qml -dmg; 
        find . | grep dmg;
      fi
    - if [ ! -z "${WEBASM}" ]; then
        echo "Build WEBASM in /home/travis/build/[secure]/${BIN}";
        git remote set-url origin https://${GITHUB_TOKEN}@github.com/${GITHUB_USERNAME}/${BIN};
        git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*";
        git fetch --all;
        git config --global user.name "${GITHUB_USERNAME}";
        git config --global user.email "${GITHUB_EMAIL}";
        echo "WEBASM make build folder and run docker";
        mkdir build;
        docker run --rm -v "${PWD}:/project/source" 
          -v "${PWD}/build:/project/build" maukalinow/qtwasm_builder:${QT_WASM_VER};
        rm -rf build/{Makefile,*.o,*.cpp};
        git checkout --track origin/gh-pages;
        mv build/* .;
        rm -rf build;
        sudo mv "${BIN}.html" index.html;
        echo "Created WEBASM";
        ls -lh;
        git add --all;
        git commit -sm "Update WebAssembly";
      fi    

after_success:
    - if [ "${TRAVIS_PULL_REQUEST}" != false ] || [ "${TRAVIS_BRANCH}" != "master" ]; then
        echo "This is not the master branch, no deploy will be done";
        travis_terminate 0;
      fi
    # The update.sh file from [mini-qml](https://github.com/patrickelectric/mini-qml) 
    - wget -c https://raw.githubusercontent.com/${GITHUB_USERNAME}/${BIN}/master/deploy/upload.sh;
    - if [ ! -z "${APPIMAGE}" ]; then bash ./upload.sh ${ARTIFACT}; bash ./upload.sh ${ARTIFACT_ZSYNC}; fi
    - if [ ! -z "${DMG}" ]; then bash ./upload.sh $ARTIFACT; fi
    - if [ ! -z "${WEBASM}" ]; then git push origin gh-pages; fi
```
After the first run at Travis, you can go into settings and add all the Environment Variables, and then remove this:

```
before_install:
    - if [ -z "${GITHUB_TOKEN}" ]; then 
        export GITHUB_TOKEN="${github_token}";
      fi
    - if [ -z "${GITHUB_USERNAME}" ]; then 
        export GITHUB_USERNAME=YOUR_GITHUB_USERNAME;
      fi
    - if [ -z "${GITHUB_EMAIL}" ]; then 
        export GITHUB_EMAIL="YOUR_GITHUB_EMAIL_ADDRESS";
      fi
    - if [ -z "${REPO_SLUG}" ]; then 
        export REPO_SLUG="Light-Wizzard/galaxy-calculator";
      fi
    - if [ -z "${BIN}" ]; then 
        export BIN="YOUR_EXECUTABLE_NAME";
      fi
    - if [ -z "${QTV}" ]; then 
        export QTV="qt512";
      fi
    - if [ -z "${QT_WASM_VER}" ]; then 
        export QT_WASM_VER="5.13_latest";
      fi
```

All that work just so it would not fail the first run.


This is a work in progress and nowhere near completion.