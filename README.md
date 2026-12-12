# Organizador de contratos em PDF

Dois scripts em Python que acabaram com uma tarefa manual da minha rotina na área comercial de uma incorporadora: renomear contratos em PDF no padrão da empresa e guardar cada um na pasta certa.

Criei com apoio de IA. Minha parte foi definir a regra, testar com documentos reais e ajustar até funcionar com todas as variações que apareciam.

## O problema

Cada contrato chegava com um nome qualquer (ex.: `TESTE.pdf`) e precisava virar `UNIDADE TORRE.pdf` (ex.: `1507 A.pdf`) e ir para a pasta daquela unidade. Com centenas de contratos, isso tomava horas.

## Como funciona

**`renomeando.py`**
1. Abre cada PDF e procura a página do **Quadro Resumo**, onde estão a unidade e a torre.
2. Tenta ler o texto direto do PDF (PyPDF2). Se o PDF for escaneado, usa OCR (Tesseract).
3. Extrai a unidade e a torre (ou bloco) com expressões regulares.
4. Renomeia o arquivo, sem sobrescrever se já existir um com o mesmo nome.

**`movendo.py`**
1. Lê o nome de cada PDF renomeado.
2. Remove zeros à esquerda da unidade (`0009` vira `9`).
3. Cria a estrutura `TORRE/UNIDADE TORRE/` e move o arquivo para lá.

Exemplo: `1507 A.pdf` vai para `A/1507 A/1507 A.pdf`.

## Desafios que precisei resolver

- A unidade aparecia escrita de jeitos diferentes: `9`, `09`, `009`, `00009`.
- A torre podia ser letra (A, B), número (1, 2) ou "ÚNICA".
- Parte dos contratos era escaneada, sem texto selecionável, o que exigiu OCR.

## Como usar

1. Instale as bibliotecas: `pip install -r requirements.txt`
2. Instale o [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) com o idioma português e o [Poppler para Windows](https://github.com/oschwartz10612/poppler-windows/releases).
3. No topo de `renomeando.py`, preencha os caminhos do Tesseract, do Poppler e da pasta com os PDFs.
4. Coloque os PDFs numa pasta `arquivos` ao lado dos scripts.
5. Rode `python renomeando.py` e depois `python movendo.py`.

## Tecnologias

Python · PyPDF2 · pdf2image · pytesseract (Tesseract OCR) · Poppler · Regex

---

Os contratos usados nos testes não fazem parte do repositório, por conterem dados pessoais.
