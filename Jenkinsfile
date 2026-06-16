pipeline{
agent any
tools{
maven 'Maven'
}
stages{
stage('Checkout'){
steps{
git branch: 'main', url: 'https://github.com/hruday-p-n/MyMavenApp01.git'
}
}
stage('Build'){
steps{
sh 'mvn clean package'
}
}
stage('Test'){
steps{
sh 'mvn test'
}
}
stage('Run Application'){
steps{
sh 'java -jar target/MyMavenApp01-1.0-SNAPSHOT.jar'
}
}
}
post{
success{
echo 'Build Success'
}
failure{
echo 'Build Failed'
}
}
}
