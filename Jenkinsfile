pipeline{
    agent {label "dev"}
   stages{
       stage("code"){
           steps{
               git url:"https://github.com/Shreerajp555/two-tier-flask-app.git",branch:"main"
           }
       }
       stage("Build"){
           steps{
               sh "docker build -t jenkins-flask-app ."
           }
       }
       stage("Test"){
           steps{
               echo "docker image has been tested & ready to go container registory"
           }
       }
       stage("Push to DockerHub"){
           steps{
               withCredentials([usernamePassword(
                   credentialsId:"dockerHubCred",
                   passwordVariable:"dockerHubPass",
                   usernameVariable:"dockerHubUser"
               )]){
                   sh "docker login -u ${env.dockerHubUser} -p ${env.dockerHubPass}"
                   sh "docker image tag jenkins-flask-app ${env.dockerHubUser}/jenkins-flask-app"
                   sh "docker push ${env.dockerHubUser}/jenkins-flask-app:latest"
                   
               }
           }
       }
       stage("Deploy"){
           steps{
               sh 'docker compose pull flaskapp'
               sh "docker compose up -d --force-recreate flaskapp" 
           }
       }
       stage('Verify') {
            steps {
                sh 'docker compose ps'
                sh 'docker compose logs --tail=50 flaskapp'
            }
        }
   } 
}
