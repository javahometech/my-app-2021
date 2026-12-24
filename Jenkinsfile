node{
    stage('SCM Checkout'){
      git 'https://github.com/sureshkalyanasundaram1986-sketch/devops-pipelinesyntax1.git'
     }
    stage('Maven compile'){
        sh 'mvn clean install'
    }
}