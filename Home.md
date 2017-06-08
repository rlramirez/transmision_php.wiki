Bievenidos al proyecto de tranmision de datos desde un android a un servidor php con base de datos mysql
Te  invito a mirar los detalles de la aplicacion en la siguiente pagina de la wiki
[Detalles de al app](https://github.com/rlramirez/transmision_php/wiki/Tranmitir-datos-desde-Android-a-un-servidor-Mysql-con-PHP)

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
        exclude group: 'com.android.support', module: 'support-annotations'
    })
    compile 'com.android.support:appcompat-v7:25.3.1'
    compile 'com.android.support.constraint:constraint-layout:1.0.2'
    compile 'org.apache.httpcomponents:httpcore:4.4.1'
    compile 'org.apache.httpcomponents:httpclient:4.5'
    testCompile 'junit:junit:4.12'
}
android {
    useLibrary 'org.apache.http.legacy'
}