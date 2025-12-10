# Explicación Paso a Paso: Implementación de Autenticación con Passport.js

## 📋 Resumen de la Solución

Se implementó un sistema completo de autenticación utilizando **Passport.js**, migrando desde una autenticación manual a un sistema más robusto y escalable que soporta:
- Registro de usuarios con email y contraseña
- Login con email y contraseña
- Autenticación OAuth con GitHub
- Sesiones persistentes con MongoDB
- Protección de rutas mediante middleware

---

## 🔧 Paso 1: Instalación de Dependencias

### Dependencias principales instaladas:

```json
{
  "passport": "^0.7.0",
  "passport-local": "^1.0.0",
  "passport-github2": "^0.1.12",
  "express-session": "^1.17.3",
  "connect-mongo": "^5.1.0",
  "bcrypt": "^5.1.1",
  "dotenv": "^16.3.1"
}
```

**Explicación:**
- `passport`: Framework de autenticación modular
- `passport-local`: Estrategia para autenticación con email/contraseña
- `passport-github2`: Estrategia para OAuth con GitHub
- `express-session`: Manejo de sesiones en Express
- `connect-mongo`: Almacenamiento de sesiones en MongoDB
- `bcrypt`: Encriptación de contraseñas
- `dotenv`: Variables de entorno (para credenciales de GitHub)

---

## 🔐 Paso 2: Configuración de Passport (`src/config/passport.config.js`)

### 2.1 Estructura General

Se creó un archivo de configuración que inicializa todas las estrategias de Passport:

```javascript
const initializePassport = () => {
    // Configuración de estrategias
    // Serialización/Deserialización de usuarios
}
```

### 2.2 Estrategia de Registro (`register`)

**Objetivo:** Registrar nuevos usuarios en la base de datos

**Flujo:**
1. Recibe datos del formulario (first_name, last_name, email, age, password)
2. Verifica si el usuario ya existe por email
3. Si no existe, crea un hash de la contraseña con bcrypt
4. Guarda el usuario en MongoDB
5. Retorna el usuario creado o error

**Código clave:**
```javascript
passport.use('register', new LocalStrategy(
    {passReqToCallback:true, usernameField:'email'}, 
    async (req, username, password, done) => {
        // Validación de usuario existente
        // Creación de hash: createHash(password)
        // Creación de usuario en BD
    }
))
```

### 2.3 Estrategia de Login (`login`)

**Objetivo:** Autenticar usuarios existentes

**Flujo:**
1. Busca usuario por email
2. Verifica si el usuario existe
3. Compara la contraseña ingresada con el hash almacenado
4. Retorna el usuario si las credenciales son válidas

**Código clave:**
```javascript
passport.use('login', new LocalStrategy(
    {usernameField:'email'}, 
    async (username, password, done) => {
        // Búsqueda de usuario
        // Validación: isValidPassword(user, password)
        // Retorno de usuario autenticado
    }
))
```

### 2.4 Estrategia de GitHub OAuth (`github`)

**Objetivo:** Permitir login con cuenta de GitHub

**Flujo:**
1. Usuario hace clic en "Login with GitHub"
2. Redirige a GitHub para autorización
3. GitHub retorna el perfil del usuario
4. Si el usuario no existe en BD, se crea automáticamente
5. Si existe, se autentica directamente

**Código clave:**
```javascript
passport.use('github', new GitHubStrategy({
    clientID: process.env.CLIENT_ID,
    clientSecret: process.env.CLIENT_SECRET,
    callbackURL: 'http://localhost:8080/api/sessions/githubcallback'
}, async(accessToken, refreshToken, profile, done) => {
    // Búsqueda o creación de usuario
    // Retorno de usuario autenticado
}))
```

### 2.5 Serialización y Deserialización

**Serialización:** Guarda solo el ID del usuario en la sesión
```javascript
passport.serializeUser((user, done) => {
    done(null, user._id)
})
```

**Deserialización:** Recupera el usuario completo desde la BD usando el ID
```javascript
passport.deserializeUser(async (id, done) => {
    let user = await userModel.findById(id)
    done(null, user)
})
```

---

## 🛠️ Paso 3: Configuración en la Aplicación Principal (`src/app.js`)

### 3.1 Importación e Inicialización

```javascript
import passport from 'passport';
import initializePassport from './config/passport.config.js';

// Inicializar Passport
initializePassport();
app.use(passport.initialize());
app.use(passport.session());
```

**Orden importante:**
1. Primero se inicializa Passport con `initializePassport()`
2. Luego se agrega el middleware `passport.initialize()`
3. Finalmente `passport.session()` para manejar sesiones

### 3.2 Configuración de Sesiones con MongoDB

```javascript
app.use(session({
    store: MongoStore.create({
        mongoUrl: "mongodb://127.0.0.1:27017/segunda_entrega",
        mongoOptions: { useNewUrlParser: true, useUnifiedTopology: true },
        ttl: 10 * 60  // 10 minutos de vida de sesión
    }),
    secret: "Th1s1sA5ecret",
    resave: false,
    saveUninitialized: true
}))
```

**Beneficios:**
- Sesiones persistentes en MongoDB (sobreviven reinicios del servidor)
- TTL (Time To Live) de 10 minutos
- Secret para firmar las cookies de sesión

### 3.3 Middleware de Protección de Rutas

```javascript
app.use((req, res, next) => {
    if(!req.session.user) {
        return res.redirect('/users/login')
    }
    next()
})
```

**Función:** Redirige a login si el usuario no está autenticado

---

## 🛣️ Paso 4: Rutas de Autenticación (`src/routes/sessions.router.js`)

### 4.1 Ruta de Registro

**Antes (código comentado):**
- Validación manual de datos
- Verificación manual de usuario existente
- Hash manual de contraseña
- Creación directa en BD

**Ahora (con Passport):**
```javascript
router.post('/register', 
    passport.authenticate('register', {failureRedirect:'/failregister'}), 
    async (req, res) => {
        res.send({status:'success', msg:"User registered"})
    }
)
```

**Ventajas:**
- Lógica de autenticación centralizada
- Manejo automático de errores
- Código más limpio y mantenible

### 4.2 Ruta de Login

**Antes:**
- Búsqueda manual de usuario
- Comparación manual de contraseñas
- Asignación manual de roles

**Ahora:**
```javascript
router.post('/login', 
    passport.authenticate('login', {failureRedirect:'/faillogin'}), 
    async (req, res) => {
        // Asignación de rol (admin/user)
        req.session.user = {
            first_name: req.user.first_name,
            last_name: req.user.last_name,
            age: req.user.age,
            email: req.user.email,
            rol: rol
        }
        res.send({status:'success', payload: req.session.user})
    }
)
```

**Mejoras:**
- `req.user` ya contiene el usuario autenticado
- Validación de credenciales automática
- Redirección automática en caso de fallo

### 4.3 Rutas de GitHub OAuth

**Ruta de inicio:**
```javascript
router.get('/github', 
    passport.authenticate('github', {scope:['user:email']}), 
    async(req, res) => {}
)
```
- Redirige a GitHub para autorización
- Solicita acceso al email del usuario

**Ruta de callback:**
```javascript
router.get('/githubcallback',
    passport.authenticate('github', {failureRedirect:'/login'}),
    async (req, res) => {
        req.session.user = req.user
        res.redirect('/')
    }
)
```
- Recibe la respuesta de GitHub
- Autentica al usuario
- Crea la sesión
- Redirige al home

### 4.4 Ruta de Logout

```javascript
router.get('/logout', (req, res) => {
    req.session.destroy(err => {
        if(!err) return res.status(200).send("deslogueo exitoso")
        else res.send("fallo el deslogueo")
    })
})
```

---

## 🔒 Paso 5: Utilidades de Seguridad (`src/utils/bcrypt.js`)

### 5.1 Función de Hash

```javascript
export const createHash = password => 
    bcrypt.hashSync(password, bcrypt.genSaltSync(10))
```

**Parámetros:**
- `password`: Contraseña en texto plano
- `genSaltSync(10)`: Genera un salt con 10 rondas (más seguro, más lento)

### 5.2 Función de Validación

```javascript
export const isValidPassword = (user, password) => 
    bcrypt.compareSync(password, user.password)
```

**Función:** Compara la contraseña ingresada con el hash almacenado

---

## 🗄️ Paso 6: Modelo de Usuario (`src/models/user.model.js`)

```javascript
const userSchema = new mongoose.Schema({
    first_name: String,
    last_name: String,
    email: {
        type: String,
        unique: true  // Evita duplicados
    },
    age: Number,
    password: String  // Almacena el hash, no la contraseña
})
```

**Características:**
- Email único (índice único en MongoDB)
- Password almacenado como hash
- Estructura simple y escalable

---

## 🎨 Paso 7: Frontend (`public/js/login.js` y `register.js`)

### 7.1 Login

```javascript
fetch('/api/sessions/login', {
    method: "POST",
    body: JSON.stringify(obj),
    headers: { 'Content-Type': 'application/json' }
}).then(result => {
    if(result.status === 200) {
        window.location.replace('/')
    }
})
```

### 7.2 Registro

```javascript
fetch('/api/sessions/register', {
    method: "POST",
    body: JSON.stringify(obj),
    headers: { 'Content-Type': 'application/json' }
}).then(result => {
    if(result.status === 200) {
        window.location.replace('/users/login')
    }
})
```

---

## 📊 Comparación: Antes vs Después

### ❌ Antes (Sin Passport)

**Problemas:**
- Lógica de autenticación duplicada en cada ruta
- Validación manual de credenciales
- Manejo manual de errores
- Difícil agregar nuevas estrategias de autenticación
- Código repetitivo y propenso a errores

**Ejemplo de código anterior:**
```javascript
// Validación manual
const user = await userModel.findOne({email})
if(!user) return res.status(401).send({...})
if(!isValidPassword(user, password)) return res.status(403).send({...})
// ... más código manual
```

### ✅ Después (Con Passport)

**Ventajas:**
- Lógica centralizada en estrategias
- Validación automática
- Manejo automático de errores
- Fácil agregar nuevas estrategias (Google, Facebook, etc.)
- Código más limpio y mantenible
- Estándar de la industria

**Ejemplo de código actual:**
```javascript
// Todo manejado por Passport
passport.authenticate('login', {failureRedirect:'/faillogin'})
```

---

## 🔄 Flujo Completo de Autenticación

### Flujo de Registro:
1. Usuario completa formulario → Frontend (`register.js`)
2. POST `/api/sessions/register` → Backend
3. Passport ejecuta estrategia `register`
4. Validación y creación de usuario
5. Hash de contraseña con bcrypt
6. Guardado en MongoDB
7. Respuesta exitosa → Redirección a login

### Flujo de Login:
1. Usuario completa formulario → Frontend (`login.js`)
2. POST `/api/sessions/login` → Backend
3. Passport ejecuta estrategia `login`
4. Búsqueda de usuario por email
5. Validación de contraseña con bcrypt
6. Asignación de rol (admin/user)
7. Creación de sesión en MongoDB
8. Respuesta exitosa → Redirección a home

### Flujo de GitHub OAuth:
1. Usuario hace clic en "Login with GitHub"
2. GET `/api/sessions/github` → Redirige a GitHub
3. Usuario autoriza en GitHub
4. GitHub redirige a `/api/sessions/githubcallback`
5. Passport ejecuta estrategia `github`
6. Búsqueda o creación de usuario
7. Creación de sesión
8. Redirección a home

---

## 🎯 Puntos Clave de la Solución

1. **Separación de responsabilidades:**
   - Configuración de Passport separada de las rutas
   - Utilidades de seguridad en archivos dedicados

2. **Seguridad:**
   - Contraseñas hasheadas con bcrypt (nunca en texto plano)
   - Sesiones firmadas con secret
   - Almacenamiento seguro en MongoDB

3. **Escalabilidad:**
   - Fácil agregar nuevas estrategias (Google, Facebook, etc.)
   - Código modular y reutilizable

4. **Mantenibilidad:**
   - Código más limpio y organizado
   - Menos duplicación
   - Estándares de la industria

---

## 🚀 Próximos Pasos Sugeridos

1. **Variables de entorno:**
   - Mover secret de sesión a `.env`
   - Configurar CLIENT_ID y CLIENT_SECRET de GitHub

2. **Validación:**
   - Agregar validación de datos con librerías como `joi` o `express-validator`

3. **Mejoras de seguridad:**
   - Implementar rate limiting
   - Agregar CSRF protection
   - Implementar refresh tokens

4. **Nuevas estrategias:**
   - Agregar autenticación con Google
   - Agregar autenticación con Facebook

---

## 📝 Conclusión

La solución implementada transforma un sistema de autenticación manual en uno profesional usando Passport.js, mejorando significativamente la seguridad, mantenibilidad y escalabilidad del código. El sistema ahora soporta múltiples métodos de autenticación y sigue las mejores prácticas de la industria.
