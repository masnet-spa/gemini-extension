# Masnet para Gemini CLI

Extensión de Gemini CLI que conecta el asistente con Masnet, el software de las empresas que venden al Estado de
Chile. Con su cuenta de Masnet y sus permisos, usted consulta desde la terminal licitaciones de Mercado Público, la
ficha y lo que exigen las bases, las respuestas de KIM con sus fuentes, el calce con el catálogo de productos de su
empresa, precios y reportes de mercado, las órdenes de compra de su empresa y sus pendientes. Si usted concede la
escritura, el asistente también deja sus notas, recordatorios y marcas, que se deshacen durante 24 horas, y prepara
correos, decisiones, líneas de oferta y otros cambios que usted confirma en Masnet.

## Instalación

```bash
gemini extensions install https://github.com/masnet-spa/gemini-extension
```

Luego, dentro de Gemini CLI, autorice el acceso:

```text
/mcp auth masnet
```

Se abre accounts.masnet.com en el navegador para que usted autorice, elija la empresa y vea lo que concede. Antes,
quien administra la empresa debe habilitar "Asistentes externos" en Masnet (Empresa, Integraciones), decidir si los
asistentes pueden escribir o proponer cambios de configuración y admitir clientes que no son ChatGPT ni Claude,
porque Gemini CLI se registra como un cliente propio.

## Qué incluye

- `gemini-extension.json`: declara el servidor MCP remoto de Masnet (`https://mcp.masnet.com/mcp`) con OAuth y los
  alcances de lectura, escritura y Administración.
- `GEMINI.md`: el contexto con las reglas de uso.
- `skills/`: los flujos de licitaciones, bases y KIM, mercado y precios, órdenes de compra, acciones y propuestas, y
  configuración de la empresa.

## Qué hace y qué no

- Lo propio de usted (notas, recordatorios, marcas, carpetas propias, filtros guardados) se aplica al instante y se
  deshace durante 24 horas.
- Lo que llega a otras personas o a la empresa (correos, mensajes, discusión, decisiones, aprobaciones, líneas de
  oferta, cotizaciones, Excel, tareas, flags y organización) queda como propuesta que usted revisa con su contenido
  exacto y confirma en Masnet. Usted elige el modo Manual o Automático por categoría.
- Con Administración, propone cambios en la configuración de la empresa con el antes y el después.
- Nunca oferta, retira ofertas ni acepta órdenes de compra en Mercado Público. Firmar, votar aprobaciones, pagar,
  aceptar y transferir los hace usted en Masnet.

La extensión no ejecuta programas ni scripts. La única conexión es con el servidor MCP de Masnet, autorizada por el
servidor de autorización de Masnet (`https://daas.masnet.com`). Cada pregunta a KIM queda en el historial KIM privado
de la persona.

Política de Privacidad: https://masnet.com/privacy. Términos de Servicio: https://masnet.com/terms. Detalle del
conector: https://masnet.com/ai/conectores.

## In English

Gemini CLI extension for Masnet, the software Chilean suppliers use to sell to the government. It declares the Masnet
remote MCP server with OAuth and adds context and skills for tenders, tender documents, market prices, purchase
orders, actions and proposals, and company settings. Your own notes, reminders and marks apply right away and can be
undone for 24 hours. Emails, decisions, bid lines and other changes that reach other people are proposals you confirm
in Masnet. It never acts on Mercado Público. Install with `gemini extensions install https://github.com/masnet-spa/gemini-extension` and authorize
with `/mcp auth masnet`.

## Licencia

MIT para los archivos de esta extensión. El uso del servicio de Masnet se rige por sus Términos de Servicio.
