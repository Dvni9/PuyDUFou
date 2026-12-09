# PuyDuFou — Guía Interactiva de Espectáculos (Android)

Aplicación móvil Android en Kotlin para explorar espectáculos de Puy du Fou, gestionar favoritos, consultar el mapa y personalizar ajustes.

> **Categoría:** Aplicación Móvil Android · PMDM  
> **Stack principal:** Kotlin · MVVM · Room · Fragments · SharedPreferences  
> **Autor:** Daniel San Miguel López  
> **Portfolio:** https://danielsanmiguel.vercel.app

---

## 1. Funcionalidades principales

1. **Catálogo de espectáculos y favoritos:**
   - Listado completo de espectáculos (`ShowsFragment`, `ShowsAdapter`) con base de datos `Room` (`AppDatabase`, `ShowDao`) y generador inicial (`DataGenerator`).
   - Gestión de espectáculos favoritos en tiempo real (`FavoritesFragment`, `FavoritesViewModel`).
2. **Mapa, login y preferencias:**
   - Acceso con `LoginActivity`, vista de mapa del parque (`MapFragment`) y configuración persistida con `SharedPreferencesHelper`.

---

## 2. Arquitectura del repositorio

```text
PuyDUFou/
├── .gitignore
├── app/.gitignore
├── app/build.gradle.kts
├── app/proguard-rules.pro
├── app/src/androidTest/java/com/example/puydufou/ExampleInstrumentedTest.kt
├── app/src/main/AndroidManifest.xml
├── app/src/main/java/com/example/puydufou/data/database/AppDatabase.kt
├── app/src/main/java/com/example/puydufou/data/database/ShowDao.kt
├── app/src/main/java/com/example/puydufou/data/model/Show.kt
├── app/src/main/java/com/example/puydufou/data/repository/DataGenerator.kt
├── app/src/main/java/com/example/puydufou/data/repository/ShowRepository.kt
├── app/src/main/java/com/example/puydufou/ui/favorites/FavoritesFragment.kt
├── app/src/main/java/com/example/puydufou/ui/favorites/FavoritesViewModel.kt
├── app/src/main/java/com/example/puydufou/ui/login/LoginActivity.kt
├── app/src/main/java/com/example/puydufou/ui/main/MainActivity.kt
├── app/src/main/java/com/example/puydufou/ui/map/MapFragment.kt
├── app/src/main/java/com/example/puydufou/ui/settings/SettingsFragment.kt
├── app/src/main/java/com/example/puydufou/ui/shows/ShowsFragment.kt
└── ... (17 archivos adicionales)
```

---

## 3. Puesta en marcha

```bash
# Clonar el repositorio
git clone https://github.com/Dvni9/PuyDUFou.git
cd PuyDUFou

# Ejecutar
# Abrir proyecto en Android Studio y ejecutar en emulador
./gradlew assembleDebug
```

---

## 4. Tecnologías utilizadas

| Capa | Tecnología | Uso |
|---|---|---|
| Lenguaje | Kotlin | Activities, Fragments y ViewModels |
| Persistencia | Room + SharedPreferences | Catálogo local y preferencias |
| Arquitectura | MVVM + Repository | Gestión limpia del estado |
