# Focus BCB — Pipeline de Coleta, Resumo com IA e Envio

Toda semana, este projeto baixa o boletim **Focus** do Banco Central do Brasil,
extrai o texto do PDF, gera um **resumo executivo com um agente de IA** e o
**envia por e-mail**, sem intervenção manual.

A ideia central: **o código cuida da mecânica e das regras; o agente cuida da
redação.** O agente nunca inventa números — toda mediana citada precisa estar
no texto original do boletim.

## Fluxo

```
Segunda, 9h15 (BRT)                      Rotina do agente                  Envio
GitHub Action "Focus Download"     →     lê o .txt mais recente      →     GitHub Action "Focus Enviar"
baixa o PDF e extrai o texto             checa frescor e sanidade          dispara com o push do HTML
(commita em data/)                       escreve o resumo em HTML          e envia por SMTP (Gmail)
                                         (commita em output/focus/)
```

1. **Download e extração (Python + GitHub Actions)** —
   [`focus-download.yml`](.github/workflows/focus-download.yml) roda toda
   segunda: [`baixar_focus.py`](src/baixar_focus.py) baixa o PDF mais recente
   e [`extrair_texto.py`](src/extrair_texto.py) extrai o texto com
   `pdfplumber`. Os arquivos são commitados em `data/`.
2. **Resumo pelo agente de IA** — um agente (Claude Code, em rotina agendada)
   segue o roteiro de [`routine-prompt.md`](routine-prompt.md):
   - pega o `.txt` mais recente e confere a **data** (mais de 7 dias: para;
     de 4 a 7 dias: marca o e-mail como `[REVISAR]`);
   - faz um **teste de sanidade** do texto (tamanho mínimo e presença de
     `IPCA`, `Selic` e `PIB`), para detectar mudança de layout do PDF;
   - escreve o resumo executivo, a tabela das principais medianas e as três
     principais revisões da semana, **citando os números entre aspas**;
   - confere se as medianas batem com o texto e só então publica o HTML em
     `output/focus/`. Em qualquer falha, para sem publicar — e nada é enviado.
3. **Envio por e-mail** — o push do HTML dispara
   [`focus-enviar.yml`](.github/workflows/focus-enviar.yml), que roda
   [`enviar_email.py`](src/enviar_email.py) (SMTP SSL do Gmail, corpo em HTML
   com versão em texto simples).

## Regras de projeto

- **Nunca inventar número.** O agente só cita valores presentes no texto do
  boletim; quando não há hipótese sólida para uma revisão, escreve "sem
  hipótese clara — pode ser ruído amostral".
- **Falhar sem enviar.** Dado velho, texto incompleto ou layout diferente
  interrompem a rotina antes da publicação.
- **Credenciais fora do código.** Remetente, senha de app e destinatários
  ficam nos *Secrets* do repositório (`FOCUS_SMTP_USER`,
  `FOCUS_SMTP_APP_PASSWORD`, `FOCUS_EMAIL_DEST`, `FOCUS_EMAIL_BCC`).
- **Feriados.** Quando a segunda é feriado, o BCB publica no dia útil
  seguinte; o download recua um dia por vez até encontrar o PDF.

## Estrutura

```
.
├── src/
│   ├── baixar_focus.py         # Baixa o PDF mais recente do Focus
│   ├── extrair_texto.py        # Extrai o texto do PDF para .txt
│   └── enviar_email.py         # Envia o resumo HTML por e-mail (tem --dry-run)
├── tests/                      # Testes (pytest; offline e de rede)
├── data/                       # PDFs e textos baixados (focus_AAAA-MM-DD.{pdf,txt})
├── output/focus/               # Resumos em HTML (focus_AAAA-MM-DD.html)
├── routine-prompt.md           # Roteiro do agente que escreve o resumo
├── .github/workflows/          # focus-download.yml e focus-enviar.yml
├── demo.py                     # Roda download + extração localmente
└── requirements.txt            # Dependências fixadas
```

Exemplos de resumo gerado: [`output/focus/`](output/focus/).

## Como rodar localmente

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # PowerShell (Windows)
# source .venv/bin/activate         # bash/zsh (Linux/macOS)
python -m pip install -r requirements.txt

python demo.py                      # baixa o PDF e extrai o texto
python demo.py --abrir              # idem, e abre o .txt no navegador

python src/baixar_focus.py                    # só o download
python src/extrair_texto.py --pdf caminho.pdf # extrai de um PDF específico
python src/enviar_email.py --dry-run          # monta o e-mail sem enviar
```

## Testes

```bash
pytest -m "not network"   # rápidos, sem rede
pytest -m network         # fazem download real do BCB
pytest                    # todos
```
