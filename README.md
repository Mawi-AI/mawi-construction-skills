# Mawi Construction Skills for Claude Code

Skills de Claude Code especializados en construccion para America Latina. Generados por [Mawi](https://mawi.io), la plataforma de gestion de proyectos de construccion.

## Skills disponibles

| Skill | Comando | Descripcion |
|-------|---------|-------------|
| **Presupuesto** | `/presupuesto` | Genera un presupuesto jerarquico a partir de PDF, Excel, imagen o descripcion de obra |
| **Comparador** | `/comparador` | Compara 2+ cotizaciones de proveedores con tabla comparativa y recomendacion |
| **Planos** | `/planos` | Analiza planos de construccion extrayendo dimensiones, areas y especificaciones |
| **Materiales** | `/materiales` | Extrae lista de materiales con cantidades estimadas desde planos, presupuestos o descripciones |

## Instalacion

### Opcion 1: Como plugin de Claude Code (recomendado)

Agrega el plugin a tu configuracion de Claude Code:

```bash
claude plugins add mawi-ai/mawi-construction-skills
```

O manualmente en `~/.claude/settings.json`:

```json
{
  "plugins": [
    "mawi-ai/mawi-construction-skills"
  ]
}
```

### Opcion 2: Copiar skills manualmente

Clona el repo y copia los skills a tu proyecto o directorio personal:

```bash
# Para un proyecto especifico
git clone https://github.com/mawi-ai/mawi-construction-skills.git
cp mawi-construction-skills/.claude/skills/*.md tu-proyecto/.claude/skills/

# Para uso global (todos tus proyectos)
cp mawi-construction-skills/.claude/skills/*.md ~/.claude/skills/
```

### Opcion 3: Directorio compartido

Clona el repo y usalo como directorio adicional:

```bash
git clone https://github.com/mawi-ai/mawi-construction-skills.git ~/mawi-skills
claude --add-dir ~/mawi-skills
```

## Uso

Una vez instalados, los skills aparecen como comandos slash en Claude Code:

### `/presupuesto` — Genera un presupuesto de construccion

```
/presupuesto

# Claude te pedira el input: PDF, Excel, imagen o descripcion de obra
# Genera:
#   - Tabla markdown con codigo, descripcion, unidad, cantidad, precio, total
#   - Resumen ejecutivo con costo/m2
#   - JSON estructurado listo para importar
```

**Ejemplo:**
```
/presupuesto
> Necesito un presupuesto para una casa de 2 niveles, 180m2, 
> mamposteria confinada, acabados intermedios, en San Jose Costa Rica
```

### `/comparador` — Compara cotizaciones de proveedores

```
/comparador

# Adjunta 2 o mas cotizaciones (PDF, fotos, Excel)
# Genera:
#   - Tabla comparativa item por item
#   - Items faltantes por proveedor
#   - Analisis de condiciones comerciales
#   - Alertas (precios atipicos, specs diferentes)
#   - Recomendacion con puntuacion
```

**Ejemplo:**
```
/comparador
> Compara estas 3 cotizaciones de acero para el proyecto Torre Norte
> [adjunta cotizacion1.pdf, cotizacion2.pdf, cotizacion3.xlsx]
```

### `/planos` — Analiza planos de construccion

```
/planos

# Adjunta imagenes o PDFs de planos
# Genera:
#   - Tipo de plano identificado
#   - Dimensiones y areas
#   - Lista de espacios con m2
#   - Elementos estructurales
#   - Puertas y ventanas
#   - Especificaciones tecnicas
```

**Ejemplo:**
```
/planos
> [adjunta planta-arquitectonica.pdf]
> Necesito las areas de cada espacio y el area total construida
```

### `/materiales` — Extrae lista de materiales

```
/materiales

# A partir de planos, presupuesto, descripcion o fotos
# Genera:
#   - Lista agrupada por partida
#   - Cantidades con factor de desperdicio
#   - Especificaciones tecnicas
#   - Memoria de calculo resumida
#   - JSON para importacion
```

**Ejemplo:**
```
/materiales
> [adjunta presupuesto.pdf]
> Sacame la lista de materiales para la estructura y mamposteria,
> es mamposteria confinada con bloques de 15cm
```

## Regiones soportadas

Los skills estan optimizados para construccion en:
- Costa Rica (CRC)
- Guatemala (GTQ)
- Honduras (HNL)
- Panama (PAB/USD)
- Nicaragua (NIO)
- El Salvador (USD)

Tambien funcionan para otros paises de Latinoamerica con precios referenciales generales.

## Integracion con Mawi

Estos skills generan output compatible con [Mawi](https://mawi.io). Puedes:

- **Importar presupuestos** directamente desde el JSON generado
- **Crear cuadros comparativos** desde el analisis del comparador
- **Generar solicitudes de materiales** desde las listas extraidas
- **Vincular planos** con presupuestos y ordenes de compra

Registrate gratis en [mawi.io](https://mawi.io) para gestionar tus proyectos de construccion.

## Contribuir

Encontraste un error en los rendimientos? Quieres agregar precios de referencia para tu pais? PRs bienvenidos.

```bash
git clone https://github.com/mawi-ai/mawi-construction-skills.git
cd mawi-construction-skills
# Edita los skills en .claude/skills/
# Envia un PR
```

## Licencia

MIT License - ver [LICENSE](LICENSE)

---

Hecho con IA por [Mawi](https://mawi.io) — Gestion de proyectos de construccion para America Latina.
