생성시 디스크 사이즈설정

    vagrant plugin install vagrant-disksize

    
    Vagrant.configure('2') do |config|
      config.vm.box = 'ubuntu/xenial64'
      config.disksize.size = '50GB'
    end

    
참고
https://github.com/sprotheroe/vagrant-disksize
