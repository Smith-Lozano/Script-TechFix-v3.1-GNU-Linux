# DOCUMENTACIÓN: Script_TechFix_v3.1_GNU-Linux.sh

## 📋 INFORMACIÓN GENERAL

- **Nombre del script:** Script_TechFix_v3.1_GNU-Linux.sh
- **Versión:** 3.1
- **Autor:** Smith Lozano
- **Tipo:** Script de soporte y diagnóstico para sistemas Linux
- **Compatibilidad:** Distribuciones basadas en Debian/Ubuntu (APT)

## 🎯 PROPÓSITO PRINCIPAL

Script integral de diagnóstico, mantenimiento, monitoreo y gestión para sistemas GNU/Linux, diseñado para técnicos y administradores de sistemas.

## 📁 ESTRUCTURA DEL MENÚ PRINCIPAL

### 1. INFORMACIÓN DEL SISTEMA
- Información básica del sistema
- Información detallada del procesador
- Información de memoria RAM
- Información de almacenamiento
- Información de hardware completo
- Logs de inicios de sesión
- Información de la distribución
- Resumen completo del sistema

### 2. DIAGNÓSTICO DE RED
- Información de interfaces de red
- Test de conectividad básica
- Test de velocidad de red
- Análisis de puertos
- Diagnóstico completo de red
- Estadísticas de red
- Configuración DNS
- Flush DNS y reinicio de red

### 3. DIAGNÓSTICO DE ALMACENAMIENTO
- Información de unidades de almacenamiento
- Test de velocidad de lectura/escritura
- Estado SMART de discos
- Análisis de espacio en disco
- Diagnóstico completo de almacenamiento
- Información de particiones
- Estado de filesystems
- Benchmark de IO

### 4. GESTIÓN DE USUARIOS
- Listar usuarios del sistema
- Información detallada de usuarios
- Crear nuevo usuario
- Eliminar usuario
- Modificar contraseña de usuario
- Ver grupos del sistema
- Ver sesiones activas
- Auditoría de seguridad de usuarios

### 5. MANTENIMIENTO
- Limpieza del sistema (SEGURA)
- Actualización del sistema
- Reparación de paquetes
- Liberación de memoria
- Optimización de discos
- Limpieza de logs (SEGURA)
- Verificación de integridad
- Mantenimiento completo automático

### 6. HERRAMIENTAS DE MONITOREO
- Instalar herramientas de monitoreo
- HTOP - Monitor de procesos avanzado
- BTOP - Monitor moderno
- NEOFETCH - Información del sistema
- Monitor del sistema en tiempo real
- Monitor de red en tiempo real
- Monitor de discos en tiempo real
- Panel de control completo

### 7. INSTALACIÓN DE SOFTWARE
- Monitoreo y estado del sistema
- Red y diagnóstico
- Almacenamiento y discos
- Seguridad básica
- Logs, auditoría y sistema
- Administración remota y sesiones
- Instalar TODAS las categorías

## 🔐 SEGURIDAD IMPLEMENTADA

### Características de Seguridad:
- **Autenticación obligatoria:** Contraseña "soporte"
- **Limpieza segura de paquetes:** Evita eliminación de paquetes críticos
- **Lista de paquetes protegidos:** +60 paquetes esenciales
- **Confirmación en operaciones peligrosas:** Eliminación de usuarios, logs, etc.
- **Auditoría de seguridad:** Verificación de usuarios, permisos, etc.
- **Manejo cuidadoso de permisos:** Uso controlado de `sudo`

### Paquetes Protegidos (NO se eliminan automáticamente):
- Sistema: `systemd*`, `linuxmint*`, `ubuntu-system-service`
- Entorno: `gnome*`, `cinnamon*`, `xorg*`, `wayland*`
- Drivers: `nvidia*`, `amd*`, `intel*`
- Navegadores: `firefox*`, `chromium*`
- Oficina: `libreoffice*`, `thunderbird*`
- Herramientas básicas: `bash*`, `apt*`, `dpkg*`, `sudo*`

## 🛠️ FUNCIONALIDADES DESTACADAS

### Diagnóstico Avanzado:
- Información detallada de CPU (frecuencias, caché, extensiones)
- Estado SMART de discos
- Análisis de red completo (ping, DNS, velocidad, puertos)
- Información de hardware detallada

### Monitoreo en Tiempo Real:
- Panel de control unificado
- Monitores específicos (CPU, RAM, Red, Discos)
- Herramientas profesionales (htop, btop, glances)

### Gestión Completa:
- Usuarios y grupos
- Procesos y servicios
- Espacio en disco y particiones

### Mantenimiento Automatizado:
- Actualización segura del sistema
- Limpieza controlada de logs
- Optimización automática
- Reparación de paquetes

### Instalación de Software:
- Categorías organizadas
- Instalación individual o masiva
- Verificación de dependencias

## 📊 SALIDAS Y LOGS

### Archivos de Log:
- **Log principal:** `/tmp/soporte_linux_YYYYMMDD_HHMMSS.log`
- **Resúmenes específicos:** `/tmp/resumen_*` y `/tmp/diagnostico_*`
- **Formatos consistentes:** Timestamp, tipo de mensaje, detalles

### Tipos de Mensajes:
- ✅ **SUCCESS:** Operaciones exitosas
- ❌ **ERROR:** Problemas detectados
- ⚠️ **WARNING:** Advertencias
- ℹ️ **INFO:** Información general

## 🎨 INTERFAZ DE USUARIO

### Características Visuales:
- **Códigos de color:** Diferentes colores para tipos de mensaje
- **Arte ASCII:** Logo de presentación
- **Menús jerárquicos:** Navegación intuitiva
- **Formato consistente:** Secciones claramente delimitadas

### Navegación:
- Menú principal → Submenús → Funciones específicas
- Opción "0" siempre vuelve al menú anterior
- Pausas automáticas entre operaciones

## ⚙️ REQUISITOS Y DEPENDENCIAS

### Sistema Operativo:
- Distribuciones basadas en Debian/Ubuntu
- Sistemas con gestor de paquetes APT

### Prerrequisitos:
- Acceso sudo para operaciones administrativas
- Conexión a internet para actualizaciones
- Espacio en /tmp para archivos temporales

### Herramientas Instalables (opcionales):
- `htop`, `btop`, `glances` (monitoreo)
- `smartmontools` (diagnóstico de discos)
- `nmap`, `tcpdump` (red)
- `ufw`, `fail2ban` (seguridad)

## ⚠️ ADVERTENCIAS IMPORTANTES

### Para el Usuario:
1. **Requiere permisos de superusuario** para muchas funciones
2. **Algunas operaciones no son reversibles** (eliminación de usuarios)
3. **Siempre verifique** antes de confirmar operaciones críticas
4. **Realice backups** antes de mantenimientos importantes

### Limitaciones Conocidas:
- Diseñado específicamente para sistemas APT
- Algunas funciones pueden no estar disponibles en todas las distribuciones
- La instalación de btop requiere conexión a GitHub

## 🔄 FLUJO DE EJECUCIÓN

1. **Autenticación** → Contraseña requerida
2. **Menú principal** → 7 categorías principales
3. **Submenús** → Funciones específicas por categoría
4. **Ejecución** → Con confirmaciones en operaciones críticas
5. **Logging** → Todas las operaciones se registran
6. **Retorno** → Vuelta al menú anterior o salida

## 📈 MÉTRICAS DEL SCRIPT

- **Líneas de código:** ~5500 líneas
- **Funciones:** ~100 funciones organizadas
- **Categorías:** 7 áreas principales de funcionalidad
- **Niveles de menú:** 3 niveles de profundidad máxima

## 🚀 USO RECOMENDADO

### Para Técnicos:
1. Diagnóstico inicial del sistema
2. Identificación de problemas
3. Aplicación de mantenimiento
4. Instalación de herramientas necesarias
5. Auditoría de seguridad

### Para Administradores:
1. Monitoreo regular del sistema
2. Mantenimiento programado
3. Gestión de usuarios y permisos
4. Auditorías de seguridad periódicas

## 📝 NOTAS FINALES

### Características Únicas:
- **Enfoque en seguridad:** Evita daños al sistema
- **Interfaz amigable:** Aunque es por terminal
- **Documentación interna:** Funciones bien comentadas
- **Modularidad:** Fácil de extender y mantener

### Repositorio:
- Disponible en: https://github.com/Smith-Lozano/Script-TechFix-v3.1-GNU-Linux

### Agradecimientos:
- Script desarrollado y mantenido por Smith Lozano
- Compatible con comunidad GNU/Linux

---

*Este script es una herramienta integral que combina diagnóstico, mantenimiento y monitoreo en una interfaz unificada, priorizando la seguridad y estabilidad del sistema.*

**Última revisión:** Versión 3.1
