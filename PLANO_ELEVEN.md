# Troca da separação de vozes para o ElevenLabs

Plano de 09/12/2026. Ainda não há nada implementado.

## Por quê

- **Custo.** No Usage da OpenAI, de 10/11 a 09/12, a separação de vozes (`gpt-4o-transcribe-diarize`) custou US$ 8,19 dos US$ 11,34. A transcrição custou US$ 3,05 e o resumo, US$ 0,10.
- **Prazo.** A OpenAI desliga o `gpt-4o-transcribe-diarize` em **26/02/2027** e não oferece nenhum modelo que separe vozes no lugar.
- **Teste.** Rodamos o ElevenLabs Scribe v3 em 3 reuniões gravadas (Planning 03, POs e Gestão de 07/12). Ele ganhou do Deepgram no texto e na separação: [spike/out/stt_comparativo.md](spike/out/stt_comparativo.md). Na Gestão com 10 pessoas, os dois serviços ficaram em ~75% de acordo com a nota, e o ElevenLabs dividiu o Marcos em 5 vozes.

## Como fica

| | Hoje | Com o ElevenLabs |
|---|---|---|
| Transcrição ao vivo (Eu e Outros) | `gpt-transcribe` por trecho | igual |
| Separação de vozes | `gpt-4o-transcribe-diarize` em janelas de 2 min, durante a reunião, com as amostras da biblioteca como referência | **uma chamada no fim**: o áudio dos Outros, só com as falas, vai inteiro para o Scribe v3 com `diarize` e `keyterms`. Volta texto e voz de cada palavra, e a voz é a mesma do começo ao fim da reunião |
| Texto final dos Outros na nota | o do `gpt-transcribe` | o do Scribe, que foi melhor no teste. O ao vivo continua servindo para a nota durante a reunião |
| Quem é quem | a OpenAI compara com as amostras da biblioteca | a comparação com a biblioteca muda de lugar (fase E0 decide para onde) |
| Custo por mês (~17 h de fala) | ~US$ 25 | **~US$ 10** com o ao vivo da OpenAI; **~US$ 4–5** se os Outros deixarem de passar pelo `gpt-transcribe` (fase E3) |

Vantagem extra: uma chamada só no fim tira as janelas, a troca de letras entre janelas e o retry por janela, o que simplifica `voices/tracker.py`. O preço é a nota não mostrar as vozes durante a reunião, só no fim. O Scribe levou 13 s para 13 min e 20 s para 30 min de áudio.

## Fases

### E0: o que falta descobrir (spike, sem mexer no app)

1. **Biblioteca de vozes no ElevenLabs.** A API tem `use_speaker_library`, que compara as vozes da reunião com pessoas cadastradas no workspace. Falta achar como cadastrar uma pessoa (API ou só o site) e testar com as amostras que o Apolo já guarda. As amostras passariam a ficar num serviço de fora, o que é dado biométrico (LGPD): **decisão do Mat**.
2. **Alternativa local.** Um modelo pequeno de "impressão de voz" (ONNX, sem torch) compara cada voz do Scribe com as amostras da biblioteca, no próprio PC. Leva segundos e não manda amostra para fora. É diferente do sherpa-onnx de novembro: lá ele separava as vozes sozinho e misturou. Aqui ele só compara trechos já separados. Medir nas 3 reuniões testadas.
3. **Juntar vozes partidas.** Com a impressão de voz, vozes muito parecidas (o Marcos dividido em 5) viram uma sugestão só. Medir o limiar na Gestão de 07/12.
4. **`infer_speaker_names`.** O Scribe tenta deduzir o nome pela conversa ("valeu, Marcos"). Ver se serve como palpite extra.
5. **Mandar só as falas.** Juntar os trechos com fala (com 0,4 s entre eles, como o tracker já faz) e guardar o mapa de tempos para voltar ao relógio da reunião. Corta ~40% dos minutos cobrados. Conferir se a separação continua boa assim.

Saída: um `spike/RESULTADOS_ELEVEN.md` com os números e a decisão entre o item 1 e o item 2.

### E1: provedores de vozes à escolha e separação no fim

- O Mat escolhe o provedor nas Configurações: **ElevenLabs**, **Deepgram**, OpenAI (até fev/2027) ou desligado. Uma interface só (`FileDiarizer.diarize_file(wav, keyterms, languages) -> palavras com voz`), com um módulo por provedor (`providers/elevenlabs_provider.py`, `providers/deepgram_provider.py`). Os erros viram `TransientError`, `QuotaError` e `CredentialsError`, como no da OpenAI.
- Os dois cobram por uso, com crédito comprado antes, como a OpenAI. O Deepgram dá US$ 200 de crédito sem prazo, cerca de 2,5 anos no uso do Mat. O ElevenLabs vende crédito avulso em Subscription ▸ ElevenAPI, válido por 12 meses, e aceita o plano grátis.
- Uma chave por provedor no Gerenciador de Credenciais (`secrets_store`, usuários `elevenlabs_api_key` e `deepgram_api_key`), um campo nas Configurações com botão "Testar".
- O spool guarda o áudio dos Outros até o fim da reunião, mesmo com "salvar áudio" desligado, e apaga ao terminar, como já faz com o resto.
- No fim: uma chamada, as vozes viram "Voz A, B..." e entram no "Quem é quem" de hoje (▶, juntar, salvar amostra). Sem chave ou com erro, a nota sai sem vozes, como hoje com a separação desligada. O retomar do spool refaz a chamada.
- Testes com provedor falso, mais um `--simulate` com as 3 reuniões reais.

### E2: quem é quem com a biblioteca

- O caminho escolhido na E0 sugere o nome de cada voz a partir da biblioteca, das pessoas do tipo de reunião (campo Pessoas, commit 39f42cd) e do `infer_speaker_names`.
- Vozes partidas da mesma pessoa vêm juntas.
- A regra do `auto` continua: o nome só entra sozinho quando todas as vozes batem e ninguém da lista "empresta" o nome.

### E3: texto final pelo Scribe e economia

- Na nota final, o texto dos Outros vem do Scribe. O do `gpt-transcribe` fica só para o ao vivo.
- Opção nas Configurações: "Transcrever os Outros ao vivo" (ligada). Desligada, os Outros só são transcritos no fim, e a conta cai para ~US$ 4–5 por mês.

### E4: limpeza antes de 26/02/2027

- Tirar o `gpt-4o-transcribe-diarize`, as janelas do `voices/tracker.py` e as referências por chamada.
- Atualizar o README e o PLANO_VOZES.md.

## Decisões do Mat

- Mandar as amostras da biblioteca para o ElevenLabs (E0.1) ou manter a comparação no PC (E0.2)?
- O áudio das reuniões da Vertis passa a ir para mais um serviço de fora. O ElevenLabs tem `enable_logging=false` (não guardar), que precisa de conferência de plano. Tudo bem?
- Plano do ElevenLabs: os 4,5 h grátis por mês não cobrem ~17 h. O Starter (US$ 6) deve cobrir, mas é preciso confirmar as horas dele.
