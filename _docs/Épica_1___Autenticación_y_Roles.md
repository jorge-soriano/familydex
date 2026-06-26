# Épica 1 — Autenticación y Roles

---

## HU-01 · Registro de administrador
*Como admin, quiero crear mi cuenta con email y contraseña, para acceder a la plataforma como padre/madre.*

**Campos:** email (único, formato válido), password (mín. 8 chars, 1 mayúscula, 1 número), confirmPassword

- Registro exitoso → crea User con role `admin`, asociado a nueva entidad `Family`, devuelve JWT con claims `userId`, `role: admin`, `familyId`
- Email ya existente → error 409 "El email ya está registrado"
- Password y confirmPassword no coinciden → error 400
- Formato de email inválido → error 400
- La contraseña se almacena hasheada con bcrypt

---

## HU-02 · Creación de cuenta hijo
*Como admin, quiero crear las cuentas de mis hijos, para que puedan acceder con credenciales propias.*

**Campos:** displayName (mín. 2 chars), username (único en la family, sin espacios), password, avatarColor (opcional, hex)

- Admin autenticado con datos válidos → crea User con role `child` vinculado al `familyId` del admin, devuelve objeto sin password
- Username ya existente en la misma familia → error 409
- Usuario autenticado sin role `admin` → error 403

---

## HU-03 · Login
*Como usuario, quiero iniciar sesión con mis credenciales, para acceder a mi espacio.*

**Campos:** username o email, password

- Credenciales correctas → devuelve JWT con claims `userId`, `role`, `familyId`, expiración 7 días
- Role `admin` → frontend redirige a `/admin/dashboard`
- Role `child` → frontend redirige a `/child/dashboard`
- Credenciales incorrectas → error 401 con mensaje genérico (no indica qué campo falla)
- Admins se identifican con `email`; hijos con `username`

---

## HU-04 · Cierre de sesión
*Como usuario, quiero cerrar sesión, para proteger mi cuenta en dispositivos compartidos.*

- Logout → frontend elimina JWT del almacenamiento local y redirige al login
- Petición con token eliminado → servidor devuelve error 401
- *Nota MVP: invalidación solo en cliente, sin blacklist de tokens en servidor*
