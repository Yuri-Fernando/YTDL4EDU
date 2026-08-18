# YTDL4EDU

### YouTube Downloader Educacional · Python · yt-dlp · Offline Learning

## Status

🟢 **Concluído — Projeto de portfólio / Automação em Python**

O **YTDL4EDU** é uma ferramenta em Python para download de vídeos e playlists do YouTube, oferecendo controle sobre **qualidade, formato e resolução máxima**.

O projeto foi desenvolvido com foco em **uso educacional e pessoal**, permitindo criar bibliotecas locais de conteúdos para estudo, workshops e treinamentos em situações nas quais uma conexão constante com a internet não seja conveniente.

Além da aplicação prática, o projeto demonstra a utilização da biblioteca **yt-dlp** para manipulação de streams, formatos e metadados de conteúdo.

---

# Sobre o Projeto

O YTDL4EDU automatiza o processo de obtenção de vídeos e playlists para acesso offline.

O fluxo principal é:

```text
URL do YouTube
      ↓
Análise do conteúdo
      ↓
Seleção de qualidade / formato
      ↓
Estimativa de tamanho
      ↓
Download
      ↓
Conteúdo disponível offline
```

A ferramenta pode trabalhar tanto com vídeos individuais quanto com playlists.

---

# Objetivo

O projeto foi desenvolvido para:

- Facilitar o acesso offline a conteúdos utilizados em estudos;
- Permitir controle sobre qualidade e formato dos arquivos;
- Estimar o tamanho dos downloads;
- Demonstrar o uso prático do `yt-dlp`;
- Explorar manipulação de streams e formatos;
- Reduzir a dependência de conexão estável durante estudos, workshops e treinamentos.

---

# Funcionalidades

- Download de vídeos;
- Download de playlists;
- Seleção de qualidade;
- Seleção por resolução máxima;
- Seleção de formato;
- Estimativa do tamanho do arquivo;
- Processamento de URLs do YouTube;
- Utilização de `yt-dlp` para manipulação dos streams;
- Suporte a arquivos processados com FFmpeg;
- Uso voltado a acesso offline e organização pessoal de conteúdo.

---

# Fluxo de Uso

```text
1. Executar o programa
        ↓
2. Informar URL do vídeo ou playlist
        ↓
3. Analisar opções disponíveis
        ↓
4. Selecionar qualidade / resolução
        ↓
5. Selecionar formato
        ↓
6. Processar o download
        ↓
7. Salvar conteúdo localmente
        ↓
8. Utilizar offline
```

---

# Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | **Python 3.7+** |
| Download / Streams | **yt-dlp** |
| FFmpeg | **imageio-ffmpeg** |
| Internet | YouTube / HTTP |
| Automação | Python |

---

# Componentes Principais

## yt-dlp

O `yt-dlp` é utilizado como componente principal para:

- Extração das informações do vídeo;
- Identificação dos formatos disponíveis;
- Seleção de qualidade;
- Download dos streams;
- Processamento de vídeos e playlists.

## imageio-ffmpeg

Utilizado para disponibilizar o FFmpeg necessário ao processamento dos arquivos de mídia.

---

# Como Executar

## Pré-requisitos

- Python 3.7 ou superior;
- Conexão com a internet;
- `yt-dlp`;
- `imageio-ffmpeg`.

Instalação:

```bash
pip install yt-dlp
pip install imageio-ffmpeg
```

---

# Execução

Clone ou baixe o repositório:

```bash
git clone <repo-url>
cd YTDL4EDU
```

Execute o script principal:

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

---

# Exemplo de Fluxo

```text
Usuário
   ↓
URL do YouTube
   ↓
yt-dlp
   ↓
Formatos disponíveis
   ↓
Qualidade escolhida
   ↓
Download
   ↓
Arquivo local
```

---

# Casos de Uso

### Estudo Offline

Download de conteúdos utilizados em estudos para acesso posterior sem conexão constante.

### Workshops

Preparação de materiais audiovisuais para ambientes com conectividade limitada.

### Treinamentos

Organização de conteúdo audiovisual para uso pessoal ou em atividades autorizadas.

### Biblioteca Pessoal

Criação de uma coleção local de materiais para consulta offline.

---

# O que este projeto demonstra

- Desenvolvimento de scripts de automação em Python;
- Integração com ferramentas externas;
- Manipulação de streams de vídeo;
- Processamento de formatos multimídia;
- Tratamento de URLs;
- Automação de downloads;
- Utilização de bibliotecas de terceiros;
- Organização de conteúdo para uso offline;
- Integração entre Python, yt-dlp e FFmpeg.

---

# Limitações

- É necessária conexão com a internet para obter os dados e realizar os downloads;
- A disponibilidade de formatos depende do conteúdo e da plataforma;
- O funcionamento está sujeito a alterações nas APIs e mecanismos utilizados pelo YouTube;
- O projeto não fornece hospedagem ou armazenamento remoto;
- O uso deve respeitar as políticas da plataforma e os direitos dos autores do conteúdo.

---

# Uso Responsável

Este projeto possui finalidade **educacional e pessoal**.

O usuário é responsável por utilizar a ferramenta de acordo com:

- As políticas do YouTube;
- As leis aplicáveis no país de utilização;
- Os direitos autorais dos conteúdos;
- As permissões relacionadas ao material baixado.

Evite qualquer uso envolvendo:

- Pirataria;
- Distribuição não autorizada;
- Reprodução comercial sem permissão;
- Violação de direitos autorais.

> O objetivo do projeto é explorar automação e facilitar o acesso offline a conteúdos cujo uso seja permitido pelo usuário.

---

# Melhorias Futuras

- Interface gráfica;
- Seleção avançada de formatos;
- Download paralelo de playlists;
- Fila de downloads;
- Retomada automática de downloads interrompidos;
- Histórico de downloads;
- Organização automática por playlist;
- Metadados e thumbnails;
- Logs estruturados;
- Configuração persistente de preferências;
- Dashboard de downloads;
- Melhor tratamento de erros;
- Empacotamento como aplicação standalone.

---

# Status Final

🟢 **Concluído**

A versão atual implementa a proposta principal do projeto:

- ✅ Download de vídeos;
- ✅ Download de playlists;
- ✅ Seleção de qualidade;
- ✅ Controle de resolução;
- ✅ Seleção de formato;
- ✅ Estimativa de tamanho;
- ✅ Integração com `yt-dlp`;
- ✅ Integração com `imageio-ffmpeg`;
- ✅ Execução via Python;
- ✅ Documentação de uso;
- ✅ Orientação para uso responsável.

O projeto permanece como uma aplicação de portfólio voltada a **automação em Python, processamento de mídia e acesso offline a conteúdos autorizados**.

---

# Licença

Uso educacional e pessoal.

Consulte a licença definida no repositório para os termos completos de utilização, modificação e distribuição.

---

# Autor

**Yuri Fernando Dubbern**

AI/ML Engineer · Python · Intelligent Automation · Generative AI · Data Engineering

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)
