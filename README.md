# AIFORM — APEX

Aplicación móvil de fitness **APEX** construida con Expo + React Native.

El código fuente está en la subcarpeta [`apex/`](./apex).

## Resumen

- **Nombre de la app:** APEX (`com.apex.fitness`)
- **Stack:** Expo ~55, React Native 0.83, TypeScript, `expo-router`, NativeWind (Tailwind), Zustand
- **Backend de datos:** Supabase
- **Integración IA:** `@anthropic-ai/sdk`
- **Plataformas objetivo:** Android, iOS y Web (vía Metro)

## Funcionalidades incluidas (rutas detectadas)

- Autenticación (`app/(auth)`)
- Navegación por tabs (`app/(tabs)`)
- Entrenamiento guiado (`guided-workout.tsx`)
- Pantalla post-entrenamiento (`post-workout.tsx`)
- Progreso del usuario (`progress.tsx`)
- Ajustes (`settings.tsx`)

## Cómo arrancar en local

```bash
cd apex
npm install
npx expo start
```

Para generar builds nativas ver `apex/eas.json` y `apex/build-local.sh`.

## Variables de entorno

Se usa un archivo `apex/.env` (no versionado) con claves de Supabase y Anthropic. Hay un ejemplo implícito en el código; crea tu propio `.env` con las claves necesarias antes de ejecutar.

## Notas

- El APK compilado se excluye del repositorio (se regenera con EAS Build).
- `node_modules/`, `dist/` y `.expo/` también se excluyen.
