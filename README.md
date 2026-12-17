# mdia-voz

Espelho do modelo de voz usado pelo Meu Designer.IA para transcrever vídeos.

- `turbo/`: modelo Whisper large-v3-turbo no formato do whisper.cpp, reduzido para q4_0, partido em pedaços de até 90 MB, e o código-fonte do whisper.cpp v1.9.5 (só o necessário para compilar o `whisper-cli`). `lista.json` diz como juntar.

Licenças: o Whisper (pesos do modelo) é da OpenAI, licença MIT. O whisper.cpp é de Georgi Gerganov e colaboradores, licença MIT (ver `LICENSE-whisper.cpp`).
