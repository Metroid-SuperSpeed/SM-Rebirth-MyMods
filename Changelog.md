## v1.0.0 — Português (Portugal) & Google Translate Edition

Lançamento inicial contendo dois pacotes de idioma independentes para *Super Metroid*, criados por **SuperSpeed** com auxílio de **Gemini Hydrogen**: uma tradução fiel em **Português de Portugal (PT-PT)** e uma edição humorística em **PT-BR** inspirada no Google Tradutor e em *Metroid Fusion: Google Translate Edition* (Metroid Construction #375).

### O que está incluído

#### 1. Português (Portugal) — `pt-pt`
* Tradução completa para **PT-PT** (`pt_PT`, 🇵🇹) mantendo chaves, quebras de linha e placeholders intactos.
* Adaptação natural de menus, descrições de itens, tutoriais e mensagens de diagnóstico/gravação.
* Créditos finais substituídos com créditos dedicados a **SuperSpeed** e **Gemini Hydrogen**.
* Metadados configurados em `mod.json` (`id`: `pt-pt`, `api`: `1`, `revision`: `1`).

#### 2. Português (Google Translate Edition) — `pt-br-google-translate`
* Edição caótica em **PT-BR** no estilo de tradução em cadeia, mantendo chaves, quebras de linha e placeholders intactos.
* Menus, itens, avisos e textos reescritos com humor e referências ao *MF GT Edition* (como *Moaning Edit*, *Timber Recovered* e *Painful Mistake*).
* Créditos finais substituídos por piadas da edição com menções a **SuperSpeed** e **Gemini Hydrogen**.
* Metadados configurados em `mod.json` (`id`: `pt-br-google-translate`, `api`: `1`, `revision`: `1`).

### Como instalar e ativar
1. Baixe o `.zip` do mod desejado na Release (certifique-se de que o `mod.json` esteja na raiz do pacote).
2. Importe ou instale na pasta de mods ou pelo menu de mods do jogo.
3. Ative o mod e escolha o idioma correspondente em:
   * **PT-PT:** **Definições > Áudio e texto > Idioma > Português (Portugal)**
   * **Google Translate Edition:** **Manias > Som e texto > Língua > Português (Google)**

### Observações
* Caso o seletor de idioma do seu build exija o rótulo padrão para listar o mod *Google Translate Edition*, altere `"language"` no JSON para `"PORTUGUÊS (BRASIL)"`.
* Se alguma linha dos créditos estourar o limite visual no ecrã final em qualquer um dos dois mods, reporte via *Issues* com captura de ecrã.
