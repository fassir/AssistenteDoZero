# 🤖 Assistente Virtual por Voz

Este projeto é um assistente virtual em Python que reconhece comandos por voz e executa buscas automáticas no YouTube, Wikipedia e Google Maps. Ideal para facilitar pesquisas rápidas usando apenas a fala ou texto, sem depender de interfaces gráficas tradicionais.

---

## 📑 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Bibliotecas Utilizadas](#bibliotecas-utilizadas)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Como Executar](#como-executar)
- [Comandos Aceitos](#comandos-aceitos)
- [Dicas de Uso](#dicas-de-uso)
- [Solução de Problemas](#solução-de-problemas)
- [Implementações Futuras](#implementações-futuras)

---

## Sobre o Projeto

O assistente permite realizar pesquisas e abrir páginas automaticamente usando comandos de voz ou texto. Você pode buscar vídeos, informações, locais e muito mais de forma prática.

---

## 📚 Bibliotecas Utilizadas

- **SpeechRecognition**: Reconhecimento de voz via Google.
- **Pyttsx3**: Síntese de voz offline.
- **Wikipedia**: Consulta de tópicos na Wikipedia.
- **Selenium**: Automação de buscas e abertura de vídeos no YouTube.
- **PyAudio**: Captura de áudio do microfone.

---

## 🖥️ Requisitos

- Python 3.7 ou superior
- Microfone funcional
- Google Chrome instalado
- Jupyter Notebook ou VSCode com suporte a notebooks

---

## ⚡ Instalação
Já é reconhecido no programa que não tenha as bibliotecas instaladas, mas caso seja necessário, instale as dependências com os seguintes comandos:

```bash
pip install SpeechRecognition pyttsx3 wikipedia selenium
```

Se tiver problemas com PyAudio:

- **Windows:**
  ```bash
  pip install pipwin
  pipwin install pyaudio
  ```
- **Linux:**
  ```bash
  sudo apt-get install portaudio19-dev
  pip install pyaudio
  ```
- **macOS:**
  ```bash
  brew install portaudio
  pip install pyaudio
  ```

---

## ▶️ Como Executar

1. Abra o arquivo `assistente.ipynb` no Jupyter Notebook ou VSCode.
2. Execute todas as células do notebook.
3. Para iniciar o assistente:
   - Execute `main_loop()` para comandos por voz.
   - Execute `main_loop_text()` para testar comandos digitando texto.

---

## 💬 Comandos Aceitos

### 🎬 YouTube
- `YouTube buscar [termo]`  
  Exemplo: `YouTube buscar música relaxante`
- `YouTube anúncio [termo]`  
  Exemplo: `YouTube anúncio receita bolo`

### 📖 Wikipedia
- `Wikipedia [termo]`  
  Exemplo: `Wikipedia Python linguagem programação`

### 🗺️ Google Maps
- `Farmácia`  
- `Google Maps restaurante`
- `Google Maps padaria`
- `Google Maps Avenida Paulista São Paulo`
- `Google Maps hotel perto de mim`
- `Google Maps supermercado`

### 🌐 Busca geral no Google
- `Buscar [termo]`
- `Pesquisar [termo]`
- `Procurar [termo]`
  Exemplo: `Buscar previsão do tempo`

### ❌ Encerrar
- `Sair`
- `Encerrar`
- `Finalizar`
- `Até mais`

---

## 💡 Dicas de Uso

- Fale de forma clara e pausada para melhor reconhecimento.
- Use um microfone de boa qualidade.
- Se o reconhecimento falhar, repita o comando ou utilize o modo texto.
- O modo texto (`main_loop_text()`) é útil para validar comandos sem microfone.

---

## 🛠️ Solução de Problemas

- **PyAudio não instala:**  
  Siga as instruções específicas para seu sistema operacional acima.

- **Erro de microfone:**  
  Verifique se o microfone está conectado e configurado corretamente.

- **Selenium não encontra Chrome:**  
  Certifique-se de que o Google Chrome está instalado e atualizado.

---

## 🚀 Implementações Futuras

- Integração com APIs de clima, controle de dispositivos IoT, lembretes e alarmes.
- Novas funções com Selenium para ampliar tarefas e melhorar a experiência do usuário.

---

Se tiver dúvidas ou problemas, consulte os comentários nas células do notebook para mais detalhes sobre cada etapa.
