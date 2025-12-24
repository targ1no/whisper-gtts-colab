# Voz para Texto e Voz Robotizada com Whisper + gTTS

Este projeto foi desenvolvido em **Python no Google Colab** e demonstra como:
- Transcrever áudios usando o modelo **Whisper** da OpenAI
- Converter o texto transcrito em voz sintetizada com **gTTS**
- Reproduzir o áudio final diretamente no Colab

## Funcionalidades
- Upload de arquivos de áudio (MP3, WAV, etc.)
- Transcrição automática com Whisper
- Conversão do texto em voz com gTTS
- Reprodução do áudio final no notebook

## Dependências
As principais bibliotecas utilizadas são:
- `whisper`
- `torch`
- `gtts`
- `ipython`

Instale todas com:
```bash
pip install -r requirements.txt
```

## ▶️ Como usar

- Abra o notebook **`notebook.ipynb`** no Google Colab.  
- Faça upload de um arquivo de áudio.  
- Execute as células para transcrever e ouvir a versão robotizada.  

## 📂 Estrutura

- **`notebook.ipynb`**: código principal  
- **`requirements.txt`**: lista de dependências  
- **`exemplos/`**: áudios de teste (opcional)  

## ✨ Próximos passos

- Adicionar tradução automática da transcrição  
- Criar interface simples para escolher idioma de entrada/saída  
- Publicar versão com histórico de transcrições  

