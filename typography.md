# Tipografía — Bosque de Olivos

Fuentes detectadas cargadas desde Google Fonts en el sitio:

```
Open Sans : 300, 400, 500, 600, 700, 800 (+ itálicas)
Anaheim   : 400
Dosis     : 200, 300, 400, 500, 600, 700, 800
```

## Roles

| Rol | Fuente | Pesos sugeridos | Notas |
|-----|--------|-----------------|-------|
| **Logotipo** | Tipografía serif clásica con caracteres en vertical (custom en el archivo del logo). | — | "Bosque de Olivos" se escribe en vertical en el logo. No imitar con CSS: usar el SVG/PNG. |
| **Titulares (H1-H2)** | **Dosis** | 600 / 700 | Geométrica humanista, redondeada, transmite calma y artesanía. |
| **Subtítulos (H3-H4)** | **Anaheim** o Dosis 500 | 400 / 500 | Anaheim aporta un toque editorial. |
| **Cuerpo de texto** | **Open Sans** | 400 / 500 | Buena legibilidad, neutra. |
| **Énfasis cuerpo** | Open Sans | 600 / 700 | Negrita para palabras clave. |
| **Citas / claims** | Dosis 300 cursiva o Open Sans 300 italic | 300 italic | Para frases del propio aceite, citas filosóficas. |

## Jerarquía recomendada

```css
h1 { font-family: "Dosis", sans-serif; font-weight: 700; letter-spacing: 0.01em; }
h2 { font-family: "Dosis", sans-serif; font-weight: 600; }
h3 { font-family: "Anaheim", "Dosis", sans-serif; font-weight: 400; }
p, li, label { font-family: "Open Sans", sans-serif; font-weight: 400; line-height: 1.6; }
strong, b { font-weight: 700; color: #902C93; }
blockquote { font-family: "Dosis", sans-serif; font-weight: 300; font-style: italic; }
```

## Detalles del logo

- **"Bosque"** aparece en **vertical** (giro 90°), en morado profundo.
- **"de Olivos"** en horizontal, mismo morado.
- Bajada: *"Aceite de oliva virgen extra ecológico"* en cuerpo pequeño, morado más sobrio.
- Se utiliza un serif clásico (estilo Trajan / Optima), no una de las fuentes web.

## Reglas

1. **Open Sans para todo cuerpo de texto**: nunca poner Dosis o Anaheim en párrafos largos.
2. **Dosis para titulares principales**: aporta carácter sin perder calidez.
3. **No mezclar más de dos familias** por composición (más logo).
4. **Tracking ligero en titulares en mayúsculas**, normal en minúsculas.
5. **Cursiva reservada para citas** del propio Bosque de Olivos o para nombres de variedad (*Picual*).
6. La marca escribe siempre "**AOVE**" en mayúsculas cuando lo abrevia.
