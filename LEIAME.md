# IMEC SCORE — app de tablet (uso da clínica)

Questionário IMEC SCORE para o consultório: 10 domínios de sintomas (0 a 10),
mais as escalas validadas PHQ-9, GAD-7, Epworth e SARC-F, e o módulo hormonal
conforme o sexo (ADAM para homens, MRS para mulheres). Calcula o índice
provisório, classifica na zona de cor e gera automaticamente o workup sugerido
(laboratório, imagem e encaminhamentos). Exporta CSV/JSON e imprime em PDF.

## Arquivos
- index.html  (o app, arquivo único)
- vercel.json (qualquer endereço abre o app, à prova de 404)

## Publicar
Suba esta pasta como um projeto Vercel separado (sugestão de nome: imec-score),
mesmo processo do avaliador. Site estático, sem build.

## Importante
- O índice de 0 a 100 e as zonas de cor são de TRIAGEM, não validados. Use para
  priorizar a investigação e calibre os pesos depois, com a sua coorte, no R.
- MoCA, genética e a imagem avançada ficam fora do app de propósito: entram por
  indicação ou no IMEC Prime.
- Dados ficam só no dispositivo até exportar.
