# Copy Audit: BTY-7484-LP1-Offer-35

**URL:** https://serum.thespadr.com/pages/serum/bty-7484-lp1-offer-35  
**Fecha de auditoría:** 2026-04-23  
**Producto:** The Spa Dr.® Age-Defying Lift & Tight Serum

---

## Resumen Ejecutivo

La landing page presenta una estructura de ventas sólida con múltiples secciones de conversión, testimonios y FAQ. Sin embargo, se identificaron **errores ortográficos, inconsistencias de copy, contenido de placeholder visible, e ingredientes contradictorios** que pueden afectar credibilidad y conversiones.

---

## 🔴 Errores Críticos

### 1. Error ortográfico: "Subcription"
- **Ubicación:** Botón/enlace debajo del CTA principal ("Try It Once - No Subcription ($38.99)")
- **Error:** "Subcription" → debería ser **"Subscription"**
- **Impacto:** Alto. Visible en zona de conversión directa. Erosiona la confianza del comprador.

### 2. Contenido de placeholder visible en el carrito (Slide-out Cart)
- **Ubicación:** Sección "My Bag" / Slide-out Cart
- **Errores:**
  - `Product Title` — texto placeholder, no nombre real del producto
  - `$00.00` — precios placeholder repetidos (precio original, precio con descuento, ahorros, subtotal)
  - `$0.00` / `$4.95` / `FREE` — datos de shipping inconsistentes/placeholder
- **Impacto:** Crítico. Si el usuario ve el carrito antes de agregar producto, ve datos falsos.

### 3. Contenido de producto equivocado en sección de ciencia (ingredientes)
- **Ubicación:** Sección "Discover the skin science behind this product" → descripción de **Resveratrol**
- **Texto actual:** "Helps counter the follicle-weakening process that accelerates with hormonal change — supporting **thicker, denser-looking strands** over time.*"
- **Problema:** Esta descripción habla de **cabello/folículos**, no de piel. Parece copiada de una landing page de un producto capilar.
- **Corrección sugerida:** Reemplazar con texto relevante al serum facial, ej: "A powerful antioxidant that helps protect skin from environmental stressors — supporting firmer, more radiant-looking skin over time.*"

### 4. Contenido de producto equivocado en sección de ciencia (ingredientes)
- **Ubicación:** Sección "Discover the skin science behind this product" → descripción de **Hyaluronic Acid**
- **Texto actual:** "Calms scalp irritation and restores moisture balance — creating a healthier foundation where **stronger hair** can thrive.*"
- **Problema:** Habla de **cuero cabelludo y cabello**, NO de piel facial. Es copy de un producto capilar.
- **Corrección sugerida:** Reemplazar con texto relevante, ej: "Attracts and retains moisture at multiple skin layers — plumping fine lines and supporting a hydrated, dewy complexion.*"

### 5. Datos clínicos de producto equivocado
- **Ubicación:** Sección "Clinically-Based Results"
- **Texto actual:**
  - "Saw **hair volume** after just 56 days*"
  - "Noticed less **hair loss** within 56 days*"
  - "Reported **hair thickness** over time.*"
  - "*Based on a Clinical Study with 33 participants over 56 days"
- **Problema:** Los resultados clínicos son de un **producto capilar**, no del serum facial. Esto es un error grave de credibilidad y potencialmente un problema regulatorio/legal.
- **Corrección sugerida:** Reemplazar con datos clínicos correspondientes al serum facial (firmeza, reducción de arrugas, hidratación, etc.) o eliminar la sección hasta tener datos correctos.

---

## 🟡 Inconsistencias y Problemas de Copy

### 6. Inconsistencia de precio en opciones de compra
- **Ubicación:** Múltiples secciones de pricing
- **Problema:** Los precios y ofertas se presentan de forma inconsistente entre las distintas secciones de compra:
  - Hero: "Subscribe & Save $29.99" con refill a $39.99
  - Más abajo: "Quick Start $48.00 → $23.99"
  - "Try It Once - No Subcription ($38.99)"
  - One Time Purchase: $60.00
- **Impacto:** Confusión sobre el precio real. El usuario ve 4+ puntos de precio diferentes para 1 botella.

### 7. Inconsistencia en conteo de reviews
- **Ubicación:** Múltiples secciones
- **Datos conflictivos:**
  - "17,756+ verified customer reviews" (sección hero y mid-page)
  - "4.6/5 | 13,925 Reviews" (sección de reseñas)
- **Impacto:** Medio. Reduce credibilidad. Debe ser un número consistente.

### 8. Inconsistencia en número de clientes
- **Ubicación:** Header vs. sección de testimonios
  - Header: "Over 300,000 Happy Customers"
  - Testimonials: "300,000+ people have firmer, smoother looking skin"
  - Cart footer: "300,000+ bottles sold"
- **Nota:** "300,000 clientes" vs "300,000 botellas vendidas" no son lo mismo. Si cada cliente compra múltiples botellas, las cifras no son congruentes.

### 9. Espacio faltante / formato roto
- **Ubicación:** Beneficios del "Quick Start"
- **Texto actual:** "FREE Welcome Kit -$43.94in Savings"
- **Corrección:** "FREE Welcome Kit - $43.94 in Savings" (falta espacio antes de "in")

### 10. "Clinically Tested" badge desconectado del estudio correcto
- **Ubicación:** Badges debajo del CTA ("Clinically Tested", "Doctor Formulated", "Non-Toxic Ingredients")
- **Problema:** El badge "Clinically Tested" apunta implícitamente a los resultados clínicos de la sección inferior, que actualmente muestran datos de un producto capilar (ver Error #5).

---

## 🟢 Problemas Menores / Sugerencias de Mejora

### 11. Errores ortográficos en testimonios de doctores
- **Ubicación:** Sección "Recommended by Doctors and Experts"
- **Error:** "Excelent Skincare" → debería ser **"Excellent Skincare"** (aparece 2 veces como título de review)

### 12. Formato inconsistente de "Mother's Day Sale"
- **Ubicación:** Sección de Subscribe & Save
- **Texto:** "Mother's Day Sale:‍FREE gifts with your order!"
- **Problema:** Hay un carácter invisible (zero-width joiner ‍) entre ":" y "FREE". Podría causar problemas de renderizado en ciertos dispositivos.

### 13. Sección duplicada completa
- **Ubicación:** La página presenta el bloque completo de hero + pricing + benefits + how it works **dos veces** (contenido repetido).
- **Problema:** Parece intencional como "segundo bloque de conversión" a mitad de página, pero el contenido es exactamente idéntico, incluyendo los mismos errores. Si se corrigen errores, deben corregirse en ambas instancias.

### 14. Información de ingredientes inconsistente
- **Ubicación:** Sección FAQ ("What ingredients are in this serum?") vs. sección "Full Ingredient list"
- **Problema:** Las dos listas de ingredientes son **diferentes**. La lista completa incluye ingredientes como "Amethyst Powder", "Green Algae Extract", "Camelina Sativa Seed Oil" que no aparecen en la FAQ, mientras que la FAQ lista ingredientes como "Glycerin", "Terminalia Ferdinandiana Fruit Extract", "Gossypium Herbaceum (Cotton) Seed Oil" que no están en la lista completa.
- **Impacto:** Medio-alto. Contradice la transparencia de marca. Los clientes con alergias podrían confundirse.

### 15. Copy truncado
- **Ubicación:** Footer del slide-out cart
- **Texto:** "SUB" — texto truncado visible al final de la página.

---

## Tabla de Prioridades

| # | Severidad | Ubicación | Problema | Acción |
|---|-----------|-----------|----------|--------|
| 5 | 🔴 Crítica | Clinical Results | Datos de producto capilar en LP de serum facial | Reemplazar con datos correctos |
| 3 | 🔴 Crítica | Resveratrol desc. | Copy de producto capilar | Reescribir para serum facial |
| 4 | 🔴 Crítica | Hyaluronic Acid desc. | Copy de producto capilar | Reescribir para serum facial |
| 1 | 🔴 Crítica | CTA zone | "Subcription" typo | Corregir a "Subscription" |
| 2 | 🔴 Crítica | Slide-out Cart | Placeholders visibles | Implementar datos dinámicos |
| 14 | 🟡 Media-Alta | FAQ vs Full List | Ingredientes contradictorios | Unificar listas |
| 7 | 🟡 Media | Reviews count | 17,756 vs 13,925 | Unificar número |
| 6 | 🟡 Media | Pricing | Precios confusos | Simplificar estructura |
| 9 | 🟡 Media | Quick Start | Espacio faltante | Fix formatting |
| 11 | 🟢 Menor | Doctor reviews | "Excelent" typo | Corregir a "Excellent" |
| 12 | 🟢 Menor | Mother's Day Sale | Carácter invisible | Limpiar texto |
| 8 | 🟢 Menor | Customer count | Botellas vs clientes | Alinear métricas |
| 15 | 🟢 Menor | Cart footer | "SUB" truncado | Completar o eliminar |
| 13 | 🟢 Info | Página completa | Secciones duplicadas | Corregir en ambas instancias |

---

## Conclusión

Los problemas más graves son la **presencia de copy de un producto capilar** en al menos 3 secciones clave (resultados clínicos, descripción de Resveratrol e Hyaluronic Acid). Esto sugiere que la página fue creada duplicando una landing page de un producto para el cabello y no se actualizó completamente el contenido. Se recomienda una revisión urgente de estas secciones antes de seguir enviando tráfico a esta página, ya que afectan directamente la credibilidad y podrían representar un riesgo regulatorio por claims clínicos incorrectos.
