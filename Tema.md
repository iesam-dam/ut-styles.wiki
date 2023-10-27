El tema es una personalización de diseño que se aplica a todos los componentes visuales de una aplicación. Normalmente se suele heredar de algún tema de Android para posteriormente personalizarlo según los colores de la marca.

Cuando se crea un proyecto, Android te crea un tema por defecto. En este módulo no es competencia la parte de diseño es por tanto que usaremos  el sistema de diseño propuesto por Google llamado **Material Design 3 (m3)**. El número 3 viene de la versión.  

Usamos este sistema porque nos ofrece un estilo y diseño nativo que está bien estudiado por Google. Lo normal es que en un proyecto de empresa, existan diseñadores que os propongan un sistema de diseño propio.

Para nuestras aplicaciones propias e incluso para proyectos empresariales es recomendable seguir las guías de estilos de Material Design 3.

# Crear un Tema
Para personalizar un tema debemos seguir los siguientes pasos:
1. Creamos un fichero llamado `themes.xml` en la carpeta `res/values/`. Si queremos crear el modo oscuro, también tendremos que meter el fichero `themes.xml` en la carpeta `res/values-night/`. Seguramente este fichero ya esté creado.
2. Cambiamos el nombre del tema y extendemos de **material design 3**. El atributo **parent** significa que extiendes de ese tema y heredas su personalización. Como nombres elegimos **AppTheme**.
```
<resources>
   <style name="Base.AppTheme" parent="Theme.Material3.Light.NoActionBar">
      ...
   </style>
   <style name="AppTheme" parent="Theme.Material3.Light.NoActionBar">
      ...
   </style>
</resources>
```
Elegimos la opción `NoActionBar` porque crearemos nuestra propia `AppBar`.
Creamos un `Base.AppTheme` para meter los colores por defecto del tema. En el style `AppTheme` meteremos los estilos personalizados.

2. Abrimos el fichero **AndroidManifest.xml** y añadimos el nombre de nuestro tema al atributo theme de la etiqueta `<application>`.

```
<application
    android:theme="@style/AppTheme"
    android:allowBackup="true"
    android:dataExtractionRules="@xml/data_extraction_rules"
    android:fullBackupContent="@xml/backup_rules"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:supportsRtl="true"
    tools:targetApi="31">
    <activity
        android:name=".MainActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

El tema elegido es el light por defecto y en el night tiene el mismo theme pero hereda de Dark: 
```
<style name="Base.AppTheme" parent="Theme.Material3.Dark.NoActionBar">
   ...
</style>

<style name="AppTheme" parent="Theme.Material3.Light.NoActionBar">
   ...
</style>
```

# Añadir colores personalizados
