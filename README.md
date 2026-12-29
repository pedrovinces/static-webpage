# pedrovinces.com.br

Página pessoal e profissional do Dr. Pedro Vinces (Medicina Intensiva, tecnologia e inteligência artificial em saúde).

Site estático num único `index.html` (CSS e JS embutidos), com os arquivos de apoio em `assets/`:

- `assets/logos/`: logos do CTI Manager, do CapacitaHub (cópias dos ícones oficiais de cada sistema) e do Vigillant.
- `assets/fontes/`: Plus Jakarta Sans (títulos) e Inter (texto), servidas pelo próprio site. A página não faz pedido a nenhum outro endereço.

## Desenho

- Cores tiradas das marcas dos sistemas: azul-noite `#0e1b26`, azul-petróleo `#0b5468`, verde-água `#7ee8cf` e azul `#1b8fb8`. O coral `#ff7a6b` aparece apenas no traçado do pulso.
- Abertura: o nome e a atividade em letras grandes. Um traçado de ECG corre na base e, a cada batimento, uma onda sai do símbolo da página e acende uma rede de pontos (medicina intensiva e inteligência artificial na mesma cena). Tudo em `canvas`, no script do fim da página. Com "reduzir movimento" ligado no aparelho, fica um quadro parado.
- Claro e escuro seguem o aparelho (`prefers-color-scheme`). Não há botão de tema.

## Editar textos

- Português: direto no HTML.
- Inglês: objeto `EN` no script ao final do `index.html` (mesmas chaves dos atributos `data-i18n`). Texto novo em português pede a chave nova no `EN`.
- **Sem foto do responsável** (decisão dele, 29/12/2026: o destaque é o nome e a atividade). O retrato antigo está no histórico do Git (`assets/pedro.webp`, até o commit `f951550`).
- Regras do conteúdo: nome, CRM e RQE sempre à vista; nota da Resolução CFM nº 2.336/2023 no rodapé; sem imagem de paciente, sem promessa de resultado e sem número de uso dos sistemas; sem e-mail na página.

## Publicação

O servidor próprio (`/usr/local/bin/sites-pedrovinces`) copia o branch `main` para o site a cada 10 minutos: **enviar ao `main` é publicar**. Mudança de desenho ou de texto nasce em outro branch e entra no `main` apenas com o "publica" do responsável. O arquivo `CNAME` é resto da época do GitHub Pages e não é copiado.
