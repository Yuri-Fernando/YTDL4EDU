# 🎬 YTDL4EDU — downloader educacional de vídeos e playlists do YouTube para estudo offline

### Python · yt-dlp · imageio-ffmpeg · FFmpeg · Jupyter Notebook

![python](https://img.shields.io/badge/python-3.7%2B-4a5563) ![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🟢 **Concluído — projeto de portfólio / automação em Python.** A versão atual implementa a proposta principal: download de vídeos e playlists, seleção de qualidade, resolução e formato, e estimativa de tamanho com `yt-dlp` + `imageio-ffmpeg`. O código está no notebook [`youtube_downloader.ipynb`](youtube_downloader.ipynb); não há testes automatizados versionados.

---

## Descrição / Contexto

O **YTDL4EDU** é uma ferramenta em Python para download de vídeos e playlists do YouTube, oferecendo controle sobre **qualidade, formato e resolução máxima**.

O projeto foi desenvolvido com foco em **uso educacional e pessoal**, permitindo criar bibliotecas locais de conteúdos para estudo, workshops e treinamentos em situações nas quais uma conexão constante com a internet não seja conveniente.

Além da aplicação prática, o projeto demonstra a utilização da biblioteca **yt-dlp** para manipulação de streams, formatos e metadados de conteúdo.

O YTDL4EDU automatiza o processo de obtenção de vídeos e playlists para acesso offline e pode trabalhar tanto com vídeos individuais quanto com playlists.

---

## 🎯 Objetivo

O projeto foi desenvolvido para:

- facilitar o acesso offline a conteúdos utilizados em estudos;
- permitir controle sobre qualidade e formato dos arquivos;
- estimar o tamanho dos downloads;
- demonstrar o uso prático do `yt-dlp`;
- explorar manipulação de streams e formatos;
- reduzir a dependência de conexão estável durante estudos, workshops e treinamentos.

---

## 🏗️ Arquitetura

Fluxo principal:

```mermaid
flowchart TB
    n1["URL do YouTube"]
    n2["Análise do conteúdo"]
    n3["Seleção de qualidade / formato"]
    n4["Estimativa de tamanho"]
    n5["Download"]
    n6["Conteúdo disponível offline"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6
```

### Componentes principais

**yt-dlp** — componente principal, utilizado para:

- extração das informações do vídeo;
- identificação dos formatos disponíveis;
- seleção de qualidade;
- download dos streams;
- processamento de vídeos e playlists.

**imageio-ffmpeg** — disponibiliza o FFmpeg necessário ao processamento dos arquivos de mídia.

| Componente | Função |
|---|---|
| `yt_dlp.YoutubeDL` | extração de metadados, listagem de formatos e download |
| `imageio_ffmpeg.get_ffmpeg_exe()` | caminho do FFmpeg usado para unir vídeo e áudio |
| Estimativa de tamanho | usa `filesize`/`filesize_approx` ou, na falta deles, bitrate (`tbr`) × duração |

---

## ⚙️ Funcionamento

### Funcionalidades

- Download de vídeos;
- download de playlists;
- seleção de qualidade;
- seleção por resolução máxima;
- seleção de formato;
- estimativa do tamanho do arquivo;
- processamento de URLs do YouTube;
- utilização de `yt-dlp` para manipulação dos streams;
- suporte a arquivos processados com FFmpeg;
- uso voltado a acesso offline e organização pessoal de conteúdo.

### Fluxo de uso

```mermaid
flowchart TB
    n1["1. Executar o programa"]
    n2["2. Informar URL do vídeo ou playlist"]
    n3["3. Analisar opções disponíveis"]
    n4["4. Selecionar qualidade / resolução"]
    n5["5. Selecionar formato"]
    n6["6. Processar o download"]
    n7["7. Salvar conteúdo localmente"]
    n8["8. Utilizar offline"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7 --> n8
```

### Exemplo de fluxo

```mermaid
flowchart TB
    n1["Usuário"]
    n2["URL do YouTube"]
    n3["yt-dlp"]
    n4["Formatos disponíveis"]
    n5["Qualidade escolhida"]
    n6["Download"]
    n7["Arquivo local"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7
```

---

## 🛠️ Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | **Python 3.7+** |
| Download / Streams | **yt-dlp** |
| FFmpeg | **imageio-ffmpeg** |
| Internet | YouTube / HTTP |
| Automação | Python |

---

## 🚀 Aplicações

- **Estudo offline** — download de conteúdos utilizados em estudos para acesso posterior sem conexão constante.
- **Workshops** — preparação de materiais audiovisuais para ambientes com conectividade limitada.
- **Treinamentos** — organização de conteúdo audiovisual para uso pessoal ou em atividades autorizadas.
- **Biblioteca pessoal** — criação de uma coleção local de materiais para consulta offline.

### O que este projeto demonstra

- Desenvolvimento de scripts de automação em Python;
- integração com ferramentas externas;
- manipulação de streams de vídeo;
- processamento de formatos multimídia;
- tratamento de URLs;
- automação de downloads;
- utilização de bibliotecas de terceiros;
- organização de conteúdo para uso offline;
- integração entre Python, yt-dlp e FFmpeg.

---

## 🗺️ Roadmap

**F0 — Núcleo de download** ✅ Concluída — vídeos, playlists, qualidade, resolução, formato e estimativa de tamanho no notebook.

Entregue na versão atual:

- ✅ Download de vídeos;
- ✅ download de playlists;
- ✅ seleção de qualidade;
- ✅ controle de resolução;
- ✅ seleção de formato;
- ✅ estimativa de tamanho;
- ✅ integração com `yt-dlp`;
- ✅ integração com `imageio-ffmpeg`;
- ✅ execução via Python;
- ✅ documentação de uso;
- ✅ orientação para uso responsável.

**F1 — Melhorias futuras** ⏳ Planejada — itens listados como próximos passos (nenhum implementado):

- interface gráfica;
- seleção avançada de formatos;
- download paralelo de playlists;
- fila de downloads;
- retomada automática de downloads interrompidos;
- histórico de downloads;
- organização automática por playlist;
- metadados e thumbnails;
- logs estruturados;
- configuração persistente de preferências;
- dashboard de downloads;
- melhor tratamento de erros;
- empacotamento como aplicação standalone.

---

## ▶️ Como rodar localmente

### Pré-requisitos

- Python 3.7 ou superior;
- conexão com a internet;
- `yt-dlp`;
- `imageio-ffmpeg`.

Instalação:

```bash
pip install yt-dlp
pip install imageio-ffmpeg
```

### Execução

Clone ou baixe o repositório:

```bash
git clone https://github.com/Yuri-Fernando/YTDL4EDU.git
cd YTDL4EDU
```

O código versionado está no notebook [`youtube_downloader.ipynb`](youtube_downloader.ipynb): abra-o no Jupyter e execute as células. Para rodar como script, exporte o notebook para `main.py` (não há `main.py` versionado no repositório) e execute:

```bash
python main.py
```

Depois:

```text
1. Cole o link do vídeo ou playlist
2. Escolha a qualidade
3. Selecione a resolução máxima ou formato
4. Inicie o download
```

Os arquivos são salvos na pasta `Downloads` do usuário. Comandos não reexecutados nesta revisão de documentação.

---

## 📁 Estrutura do repositório

```text
YTDL4EDU/
├── youtube_downloader.ipynb   # código: download, listagem de formatos e estimativa de tamanho
└── README.md
```

---

## ⚠️ Limitações

- É necessária conexão com a internet para obter os dados e realizar os downloads;
- a disponibilidade de formatos depende do conteúdo e da plataforma;
- o funcionamento está sujeito a alterações nas APIs e mecanismos utilizados pelo YouTube;
- o projeto não fornece hospedagem ou armazenamento remoto;
- o uso deve respeitar as políticas da plataforma e os direitos dos autores do conteúdo.

### Uso responsável

Este projeto possui finalidade **educacional e pessoal**.

O usuário é responsável por utilizar a ferramenta de acordo com:

- as políticas do YouTube;
- as leis aplicáveis no país de utilização;
- os direitos autorais dos conteúdos;
- as permissões relacionadas ao material baixado.

Evite qualquer uso envolvendo:

- pirataria;
- distribuição não autorizada;
- reprodução comercial sem permissão;
- violação de direitos autorais.

> O objetivo do projeto é explorar automação e facilitar o acesso offline a conteúdos cujo uso seja permitido pelo usuário.

---

## Status

🟢 **Concluído.** O projeto permanece como uma aplicação de portfólio voltada a **automação em Python, processamento de mídia e acesso offline a conteúdos autorizados**.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
