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

Para añadir colores personalizados debemos usar unas claves que usa el tema Material3. Lo mejor es usar una [página web](https://m3.material.io/theme-builder) creada para esta tarea donde se pueden escoger los colores y el configurador te genera la paleta de colores personalizada para Material3. Hay que seleccionar la opción **Custom** y una vez seleccionado los colores hay que pulsar sobre el botón **export** y seleccionar la opción **Android Views**.

Nos generá un zip con los temas para **Light** y **Dark** y los colores para cada uno de los temas.

Quedaría así para el **Tema Light**:
```
<style name="Base.AppTheme" parent="Theme.Material3.Light.NoActionBar">
    <item name="colorPrimary">@color/md_theme_light_primary</item>
    <item name="colorOnPrimary">@color/md_theme_light_onPrimary</item>
    <item name="colorPrimaryContainer">@color/md_theme_light_primaryContainer</item>
    <item name="colorOnPrimaryContainer">@color/md_theme_light_onPrimaryContainer</item>
    <item name="colorSecondary">@color/md_theme_light_secondary</item>
    <item name="colorOnSecondary">@color/md_theme_light_onSecondary</item>
    <item name="colorSecondaryContainer">@color/md_theme_light_secondaryContainer</item>
    <item name="colorOnSecondaryContainer">@color/md_theme_light_onSecondaryContainer</item>
    <item name="colorTertiary">@color/md_theme_light_tertiary</item>
    <item name="colorOnTertiary">@color/md_theme_light_onTertiary</item>
    <item name="colorTertiaryContainer">@color/md_theme_light_tertiaryContainer</item>
    <item name="colorOnTertiaryContainer">@color/md_theme_light_onTertiaryContainer</item>
    <item name="colorError">@color/md_theme_light_error</item>
    <item name="colorErrorContainer">@color/md_theme_light_errorContainer</item>
    <item name="colorOnError">@color/md_theme_light_onError</item>
    <item name="colorOnErrorContainer">@color/md_theme_light_onErrorContainer</item>
    <item name="android:colorBackground">@color/md_theme_light_background</item>
    <item name="colorOnBackground">@color/md_theme_light_onBackground</item>
    <item name="colorSurface">@color/md_theme_light_surface</item>
    <item name="colorOnSurface">@color/md_theme_light_onSurface</item>
    <item name="colorSurfaceVariant">@color/md_theme_light_surfaceVariant</item>
    <item name="colorOnSurfaceVariant">@color/md_theme_light_onSurfaceVariant</item>
    <item name="colorOutline">@color/md_theme_light_outline</item>
    <item name="colorOnSurfaceInverse">@color/md_theme_light_inverseOnSurface</item>
    <item name="colorSurfaceInverse">@color/md_theme_light_inverseSurface</item>
    <item name="colorPrimaryInverse">@color/md_theme_light_inversePrimary</item>
</style>

<style name="AppTheme" parent="Base.AppTheme">

</style>
```
Y así para el **Tema Dark**:
```
<style name="Base.AppTheme" parent="Theme.Material3.Dark.NoActionBar">
    <item name="colorPrimary">@color/md_theme_dark_primary</item>
    <item name="colorOnPrimary">@color/md_theme_dark_onPrimary</item>
    <item name="colorPrimaryContainer">@color/md_theme_dark_primaryContainer</item>
    <item name="colorOnPrimaryContainer">@color/md_theme_dark_onPrimaryContainer</item>
    <item name="colorSecondary">@color/md_theme_dark_secondary</item>
    <item name="colorOnSecondary">@color/md_theme_dark_onSecondary</item>
    <item name="colorSecondaryContainer">@color/md_theme_dark_secondaryContainer</item>
    <item name="colorOnSecondaryContainer">@color/md_theme_dark_onSecondaryContainer</item>
    <item name="colorTertiary">@color/md_theme_dark_tertiary</item>
    <item name="colorOnTertiary">@color/md_theme_dark_onTertiary</item>
    <item name="colorTertiaryContainer">@color/md_theme_dark_tertiaryContainer</item>
    <item name="colorOnTertiaryContainer">@color/md_theme_dark_onTertiaryContainer</item>
    <item name="colorError">@color/md_theme_dark_error</item>
    <item name="colorErrorContainer">@color/md_theme_dark_errorContainer</item>
    <item name="colorOnError">@color/md_theme_dark_onError</item>
    <item name="colorOnErrorContainer">@color/md_theme_dark_onErrorContainer</item>
    <item name="android:colorBackground">@color/md_theme_dark_background</item>
    <item name="colorOnBackground">@color/md_theme_dark_onBackground</item>
    <item name="colorSurface">@color/md_theme_dark_surface</item>
    <item name="colorOnSurface">@color/md_theme_dark_onSurface</item>
    <item name="colorSurfaceVariant">@color/md_theme_dark_surfaceVariant</item>
    <item name="colorOnSurfaceVariant">@color/md_theme_dark_onSurfaceVariant</item>
    <item name="colorOutline">@color/md_theme_dark_outline</item>
    <item name="colorOnSurfaceInverse">@color/md_theme_dark_inverseOnSurface</item>
    <item name="colorSurfaceInverse">@color/md_theme_dark_inverseSurface</item>
    <item name="colorPrimaryInverse">@color/md_theme_dark_inversePrimary</item>
</style>

<style name="AppTheme" parent="Base.AppTheme">

</style>
```
