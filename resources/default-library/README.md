# Biblioteca padrão (valores aproximados)

O arquivo `library.json` fornece valores iniciais à biblioteca de peças de novos usuários:
diâmetros externos típicos de fios TXL, GXL e SXL (SAE J1128) e FLRY-B (ISO 6722), além de
tamanhos comuns de revestimentos.

**Os valores são aproximados.** São referências iniciais razoáveis, não valores de folhas de
dados. Cada item está marcado como `"approximate": true`, e o aplicativo o identifica como
aproximado até que o usuário o edite. Antes de confiar nos diâmetros de feixe ou nas
recomendações de revestimento, confira as folhas de dados do fabricante.

## Peças de conectores (não verificadas)

As coleções `connectorParts` e `pinParts` fornecem carcaças, terminais e tampões de cavidade
para:

- **TE Deutsch DT** (tamanho 16): carcaças DT04 de receptáculo / DT06 de plugue, de 2, 3, 4, 6,
  8 e 12 vias; pinos e soquetes maciços ou estampados; tampão de vedação 114017.
- **TE Deutsch DTM** (tamanho 20): DTM04 / DTM06, de 2 a 12 vias; contatos maciços; tampão
  0413-204-2005.
- **TE Deutsch DTP** (tamanho 12): DTP04 / DTP06, de 2 e 4 vias; contatos maciços; tampão 114017.
- **TE AMPSEAL**: plugues 770680-1 (23 vias) e 776164-1 (35 vias); soquetes 770520-1 / -3;
  tampão de cavidade 770678-1.
- **Molex CMC**: somente terminais 64323-1029 e 64322-1039 e tampões de cavidade 64325. Não há
  carcaças CMC: não foi possível confirmar seus códigos de peça nem a disposição mista das
  cavidades.

Os códigos de peça e as faixas de bitola foram conferidos em anúncios de distribuidores
(novembro de 2026), que às vezes divergem entre si (por exemplo, 0460-202-20141 aparece listado
para 20 AWG, 18–20 AWG e 20–24 AWG). Todos os itens estão marcados como
`"approximate": true`. **Confira o desenho do fabricante antes de comprar ou crimpar.**
As travas de cunha (Deutsch W2P, W2S etc.) e outros acessórios de carcaça não são peças de
cavidade e não estão incluídos. As identificações das cavidades são números simples.
As vedações dos conectores Deutsch DT fazem parte do passa-fios da carcaça; por isso, não há
vedações listadas para as carcaças DT.