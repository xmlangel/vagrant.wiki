```
$ git clone https://github.com/ryuzee/sahara.git
 $ cd sahara
 $ bundle install
 $ vagrant plugin install sahara
```

# 확인
```
$ vagrant plugin list
sahara (0.0.17)
vagrant-berkshelf (5.1.1)
vagrant-share (1.1.6, system)
```

# sandbox 모드 시작 
```
$ vagrant sandbox on
```
# sandbox commit
```
$ vagrant sandbox commit
```
# 변경 사항을 취소하고 롤백 
```
$ vagrant sandbox rollback
```
# sandbox 모드 종료 (commit하지 않은 것은 파기된다) 
```
$ vagrant sandbox off
```
# 현재 sandbox 모드 여부 확인 
```
$ vagrant sandbox status
```

# Windows Git bash 에서 하려면 ruby 설치하고, bundler 를 설치해준후 한다.
1. https://rubyinstaller.org/downloads/ 설치

2. gem install bundler


