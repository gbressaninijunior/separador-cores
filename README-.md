# Separador de cores para estamparia

Aplicativo web para separar as cores de um desenho para estamparia têxtil (incluindo rotativa).

- **Chapadas**: cada cor predominante vira uma tela sólida.
- **Meio-tom**: cores predominantes com porcentagem de tinta por ponto (degradês preservados).
- **CMYK + 2 especiais**: processo com duas cores especiais, GCR e limite total de tinta.
- Retícula com ângulo por tela, marcas de registro e prévia de rapport no cilindro.

Tudo roda no navegador: as imagens não são enviadas a nenhum servidor.

**Receitas salvas (Supabase):** os ajustes de separação podem ser salvos e reaplicados. Ficam na tabela `receitas` do Supabase, com leitura e criação liberadas e sem apagar ou alterar (Row Level Security). O site usa apenas a chave pública (publishable).

Site estático: basta publicar o `index.html` (por exemplo, na Vercel).
