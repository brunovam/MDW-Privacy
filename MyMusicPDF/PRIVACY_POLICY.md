# 🇧🇷 PORTUGUÊS (Brasil)

# Política de Privacidade — Estantino

**Versão 2.0, em vigor desde 12/12/2026**
(Versão anterior: 1.0, de 20/11/2026.)

## 1. Quem somos (controlador dos dados)

O aplicativo **Estantino (antigo MyMusicPDF)** (pacote Android `com.mymusicpdf.app`) é oferecido por:

- **Controlador:** Bruno Vinícius Ávila Machado (pessoa física), nome comercial **Machado Digital Works**
- **Contato de privacidade / Encarregado pelo tratamento de dados pessoais:** Bruno Vinícius Ávila Machado — **machadodigitalworks@gmail.com**

Neste documento, "nós" é o controlador acima. "Você" é a pessoa que usa o aplicativo.

## 2. Resumo em linguagem simples

- **Sem conta e sem servidor próprio.** O Estantino não pede cadastro, login nem e-mail e não tem banco de dados nosso com dados dos usuários.
- **Suas partituras ficam no seu aparelho.** PDFs, anotações, repertórios, notas e preferências são guardados localmente. Nós não os recebemos, **exceto** se você escolher enviá-los pelo recurso "Reportar falha" (seção 4.6).
- **Microfone só para o afinador.** O áudio é analisado na memória do aparelho e descartado; não é gravado nem enviado.
- **Anúncios e assinatura usam serviços de terceiros** (Google AdMob, Google Play, RevenueCat), que recebem alguns dados técnicos para funcionar (seção 4).
- **Você pode pedir a exclusão** dos dados que estiverem conosco (seção 6) e exercer seus direitos da LGPD (seção 5).

## 3. Para quem é o aplicativo (idade)

O Estantino é destinado a pessoas com **16 anos ou mais**. Não direcionamos o aplicativo a crianças e não coletamos de propósito dados pessoais de crianças (pessoas com até 12 anos incompletos, segundo o Estatuto da Criança e do Adolescente). Se você é responsável legal e acredita que uma criança forneceu dados pessoais a nós, escreva para o contato da seção 1 e eliminaremos esses dados.
Adolescentes entre 16 e 17 anos devem usar o aplicativo com o conhecimento de seus responsáveis. A assinatura **Pro** só pode ser contratada por maiores de 18 anos ou com autorização do responsável legal.
Mais informações na seção 9.

## 4. Quais dados tratamos, para quê e com quem compartilhamos

### 4.1 Dados que ficam apenas no seu aparelho

Partituras em PDF, anotações vetoriais, notas de repertório em Markdown, repertórios, BPM por música, preferências e pacotes `.mymusicpdf` ficam em um banco SQLite no diretório privado do app. O backup automático do Android está desativado (`allowBackup="false"`). Nós **não temos acesso** a esses dados. Ao desinstalar o aplicativo, o Android remove os dados privados do app. Arquivos PDF que você mantém em pastas do aparelho (fora do espaço privado do app) **continuam** no aparelho, pois pertencem a você.

### 4.2 Permissões e para que servem

| Permissão (Android) | Para que usamos |
|---|---|
| `RECORD_AUDIO` (microfone) | Apenas o **Afinador Cromático**: o som é processado na memória (RAM) para calcular a frequência e descartado imediatamente. Não gravamos, não salvamos em disco e não enviamos. |
| `MANAGE_EXTERNAL_STORAGE` ("Acesso a todos os arquivos"), `READ_EXTERNAL_STORAGE` (até Android 12) e `WRITE_EXTERNAL_STORAGE` (até Android 10) | Função central do app, de **gerenciamento de documentos**: localizar e indexar as pastas de partituras PDF do seu aparelho, abrir PDFs externos, **salvar anotações diretamente nos PDFs que você escolher** e importar/exportar repertórios. Não usamos para outras finalidades. Não pedimos acesso à galeria de fotos e vídeos. |
| `INTERNET` | Carregar anúncios (plano gratuito), validar a assinatura Pro, importar PDFs de pastas públicas do Google Drive que **você** indicar, receber atualizações do app pela Google Play e abrir o seu aplicativo de e-mail no recurso "Reportar falha" (o envio é feito pelo seu app de e-mail). |
| `com.android.vending.BILLING` | Assinatura Pro pela Google Play. |
| `WAKE_LOCK` | Manter a tela ligada durante leitura, ensaio e apresentação. |
| ID de publicidade (`com.google.android.gms.permission.AD_ID`) | Permissão normal, incluída pelo SDK de anúncios, que permite ao Google AdMob usar o ID de publicidade do Android. Você pode **redefinir ou excluir** o ID de publicidade nas configurações do Android (**Configurações → Privacidade → Anúncios**). |

### 4.3 Anúncios (plano gratuito) — Google AdMob e UMP

- **O que é:** o plano gratuito mostra banners do **Google AdMob** (Google LLC) fora da tela de leitura de palco. Usuários Pro não veem anúncios.
- **Dados que o AdMob pode coletar e compartilhar automaticamente**, segundo a documentação do Google: endereço IP (que pode indicar a localização geral), interações com o app e com os anúncios (abertura do app, toques, visualizações), informações de diagnóstico e desempenho (logs de falha, tempo de abertura, travamentos, uso de energia) e identificadores do dispositivo (ID de publicidade do Android e app set ID). Esses dados são usados para **veicular anúncios, medir resultados, fazer análises e prevenir fraudes**.
- **Personalização:** o Google pode usar o ID de publicidade do dispositivo e dados técnicos para **personalizar e medir** os anúncios. Nesse tratamento, o Google atua como **controlador independente**, conforme os [Google Ads Controller-Controller Data Protection Terms](https://business.safety.google/adscontrollerterms/) (seção 7).
- **Consentimento (UMP):** onde a lei exige consentimento, o app usa a plataforma de mensagens do Google (**UMP**, *User Messaging Platform*) para pedir o seu consentimento antes de iniciar o SDK de anúncios; o formulário aparece conforme a sua região. Quando esse consentimento for exigido, você pode rever sua escolha a qualquer momento em **Configurações → seção "Assinatura e Anúncios" → "Opções de Privacidade de Anúncios"**, quando esse botão estiver disponível. **No Brasil, esse formulário normalmente não aparece, e os anúncios podem ser personalizados.**
- **Como limitar a personalização:** você pode **redefinir ou excluir o ID de publicidade** nas configurações do Android, em **Configurações → Privacidade → Anúncios** (instruções do Google: https://policies.google.com/technologies/ads). Os anúncios continuam aparecendo, mas podem ficar menos relevantes. Você também pode **remover os anúncios assinando o Pro**.
- **Responsável por esses dados:** o Google trata esses dados conforme seus próprios termos e políticas. Veja **Como o Google usa informações de sites ou apps que usam nossos serviços**: https://policies.google.com/technologies/partner-sites e a **Política de Privacidade do Google**: https://policies.google.com/privacy.
- **Base legal (art. 7º da LGPD):** o seu **consentimento**, quando solicitado pelo formulário UMP (art. 7º, I); quando o consentimento não é solicitado, o **legítimo interesse** na veiculação, personalização e medição dos anúncios e na prevenção de fraudes (art. 7º, IX, e art. 10), com respeito aos seus direitos. *(base a validar por advogado)*

### 4.4 Importação do Google Drive

- Se você usar o recurso de importar PDFs de uma pasta do Google Drive, o app acessa **apenas pastas públicas** ("qualquer pessoa com o link") que **você informar**, usando a API do Google Drive (v3) com uma chave de API do app. **Não usamos login do Google, não pedimos acesso à sua conta e não lemos seus arquivos privados do Drive.**
- Ao importar, o aplicativo faz requisições ao Google (que recebe, por exemplo, seu endereço IP e o identificador da pasta/arquivos solicitados) e baixa os PDFs para o seu aparelho. O Google trata esses dados conforme sua Política de Privacidade (https://policies.google.com/privacy) e os **Termos de Serviço das APIs do Google** (https://developers.google.com/terms).
- Nós não recebemos cópia desses PDFs nem a lista de pastas que você importa.
- **Direitos autorais:** importe somente o que você tem direito de baixar e usar (veja os Termos de Uso).
- **Base legal:** execução da funcionalidade que você pediu (art. 7º, V, da LGPD).

### 4.5 Assinatura Pro — Google Play Billing e RevenueCat

- A assinatura (mensal ou anual) é cobrada e gerenciada pela **Google Play**. **Nós não recebemos nem guardamos dados do seu cartão** ou da sua forma de pagamento.
- Para validar o seu direito ao plano Pro, usamos o **RevenueCat, Inc.** como operador (prestador de serviço) em nosso nome. O RevenueCat recebe um **identificador anônimo de usuário (App User ID)**, o token de compra da Google Play, dados de transação (produto, datas, valor, status de renovação/reembolso) e informações técnicas básicas (sistema operacional, versão do app, país e idioma). **Não enviamos seu nome nem seu e-mail.** Veja a política do RevenueCat: https://www.revenuecat.com/privacy.
- **Base legal:** execução do contrato de assinatura (art. 7º, V, da LGPD).
- **Cancelamento e gerenciamento:** pelo **Centro de Assinaturas do Google Play** (link em Configurações do app), veja os Termos de Uso.

### 4.6 Recurso "Reportar falha" (opcional)

- Você **escolhe** usar. O app só abre o seu **aplicativo de e-mail** com uma mensagem pronta para **machadodigitalworks@gmail.com** e **você decide se envia**.
- **Conteúdo do e-mail:** o e-mail é aberto **com o arquivo PDF da partitura anexado** e com informações técnicas no corpo da mensagem: nome do arquivo, origem da leitura da partitura, número de notas, compassos e páginas, e versão do app. Antes de enviar, você pode revisar a mensagem, apagar o PDF anexado ou cancelar o envio.
- **Cuidado com direitos autorais e dados pessoais:** envie o PDF apenas se ele for de sua autoria, estiver em domínio público ou se você tiver autorização para compartilhá-lo; evite anexar arquivos com dados pessoais de terceiros. O seu endereço de e-mail e o conteúdo do e-mail chegam a nós por meio do seu provedor de e-mail.
- **Para que usamos:** reproduzir e corrigir o problema relatado e responder a você. **Não** usamos para publicidade, **não** vendemos, **não** publicamos e **não** compartilhamos com terceiros, exceto o provedor de e-mail que hospeda nossa caixa de entrada (Google, Gmail).
- **Quanto tempo guardamos:** apagamos o PDF anexado e os dados técnicos em até **90 dias** depois de resolvido o problema (ou antes, se você pedir).
- **Base legal:** seu **consentimento** ao confirmar o envio (art. 7º, I, da LGPD), que você pode revogar a qualquer momento (seção 5).

### 4.7 Atualizações do app

O app pode verificar e baixar atualizações pela **Google Play** (atualização dentro do app). A Google Play trata os dados necessários conforme a política da Google.

### 4.8 O que NÃO fazemos

Não temos conta de usuário, não pedimos nome, e-mail, telefone, localização precisa, contatos, fotos ou dados de pagamento. Não usamos ferramentas próprias de analytics nem de relatório de falhas remoto. **Não vendemos dados pessoais.**

## 5. Seus direitos (LGPD, art. 18)

Você pode pedir, a qualquer momento e sem custo: confirmação de que tratamos seus dados; acesso; correção; anonimização, bloqueio ou eliminação de dados desnecessários, excessivos ou tratados em desconformidade com a lei; portabilidade; eliminação dos dados tratados com base no seu consentimento; informação sobre com quem compartilhamos dados; informação sobre a possibilidade de não consentir e suas consequências; e **revogação do consentimento**. Você também pode **peticionar à Autoridade Nacional de Proteção de Dados (ANPD)**.
**Como pedir:** escreva para **machadodigitalworks@gmail.com** com o assunto "Privacidade — Estantino". Responderemos em prazo razoável, em regra em até **15 dias**. Para sua segurança, podemos pedir informações para confirmar que o pedido é seu.
**Dados que não temos:** como não temos contas, só conseguimos localizar dados que estejam conosco se você nos informar (a) o e-mail pelo qual enviou um "Reportar falha" ou (b) o seu **ID anônimo do RevenueCat**, disponível em **Configurações → seção "Assinatura e Anúncios" → "ID do Usuário (Suporte / Acesso Testador)"**.

## 6. Retenção e exclusão de dados <a id="exclusao-de-dados"></a>

| Dado | Onde está | Por quanto tempo | Como excluir |
|---|---|---|---|
| Dados do app (partituras, anotações, repertórios, preferências) | Só no seu aparelho | Até você apagar ou desinstalar o app | Apague os itens no app ou desinstale. Arquivos PDF fora da pasta privada do app são seus e permanecem. |
| E-mails de "Reportar falha" (e PDF anexado) | Nossa caixa de e-mail | Até **90 dias** após resolver o problema | Peça por e-mail (machadodigitalworks@gmail.com). |
| Assinatura e histórico de compras (ID anônimo, token de compra, transações) | RevenueCat e Google Play | Enquanto a assinatura estiver ativa e pelo tempo necessário para cumprir obrigações legais, contábeis e fiscais e prevenir fraudes, pelo prazo exigido pela legislação aplicável | Peça por e-mail informando seu ID anônimo; solicitaremos ao RevenueCat a exclusão, ressalvado o que a lei exigir que seja mantido. |
| Dados de anúncios (IP, ID de publicidade, interações, diagnósticos) | Google (AdMob) | Conforme a política do Google | **Redefina ou exclua o ID de publicidade** nas configurações do Android e use as ferramentas do Google (https://myaccount.google.com/). |

Alguns dados podem ser mantidos para cumprir obrigação legal ou regulatória (art. 16, I, da LGPD), para exercício regular de direitos ou para prevenir fraudes. Se mantivermos, informaremos a razão.

## 7. Transferência internacional de dados

Google LLC (AdMob, Google Play e Google Drive API), RevenueCat, Inc. e o Google (Gmail), que hospeda nossa caixa de e-mail, podem tratar dados **fora do Brasil**, inclusive nos Estados Unidos. O RevenueCat informa que armazena os dados de seus clientes em centros de dados da Amazon Web Services (AWS) nos Estados Unidos.

Os papéis desses provedores, conforme seus termos de proteção de dados:

- **Google AdMob — controlador independente.** Nos [Google Ads Controller-Controller Data Protection Terms](https://business.safety.google/adscontrollerterms/), o Google e o desenvolvedor do app são **controladores independentes** dos dados pessoais tratados nos serviços abrangidos. A [lista de serviços do Google](https://business.safety.google/adsservices/) inclui o AdMob entre esses serviços, com exceção de recursos específicos do AdMob (Secure Signals e receita de anúncios por impressão no servidor), que são tratados como serviços de operador nos [Google Ads Data Processing Terms](https://business.safety.google/adsprocessorterms/). Nos anúncios exibidos no app, portanto, o Google define por conta própria como trata os dados e responde por esse tratamento conforme suas políticas.
- **RevenueCat — operador.** No [Data Processing Addendum (DPA)](https://www.revenuecat.com/dpa) do RevenueCat (vigente desde novembro de 2026), nós somos o controlador e o RevenueCat é **operador** (processor), tratando os dados de assinatura apenas para prestar o serviço e conforme nossas instruções. O RevenueCat pode usar subprocessadores, listados em https://www.revenuecat.com/subprocessors, localizados principalmente nos Estados Unidos. Para transferências sujeitas à lei europeia, o DPA prevê as cláusulas contratuais-padrão da Comissão Europeia (SCCs).
- **Google Play e Google Drive API:** tratam os dados necessários às compras e à importação de pastas públicas conforme a Política de Privacidade do Google (https://policies.google.com/privacy).

A LGPD permite a transferência internacional de dados pessoais nos casos do art. 33, entre eles quando o controlador oferece e comprova garantias de cumprimento dos princípios, dos direitos do titular e do regime de proteção de dados da lei, na forma de cláusulas-padrão contratuais (art. 33, II, "b"). A ANPD aprovou o conteúdo dessas cláusulas-padrão na Resolução CD/ANPD nº 19/2024, que também exige que o controlador disponibilize ao titular, se ele pedir, a íntegra das cláusulas usadas na transferência. Você pode fazer esse pedido pelo contato da seção 1.

## 8. Segurança

Usamos conexões criptografadas (HTTPS/TLS) para os serviços que o app acessa, mantemos os dados do app no armazenamento privado do aparelho, com backup automático desativado, e limitamos as permissões ao necessário. Nenhum sistema é 100% seguro. Se houver incidente de segurança que possa causar risco ou dano relevante, comunicaremos a ANPD e os titulares afetados, conforme a LGPD.

## 9. Crianças e adolescentes

- O app **não é direcionado a crianças** (veja a seção 3).
- Não conhecemos a idade de quem usa o app (não há cadastro). Na versão gratuita, o app mostra anúncios do Google AdMob, que **podem ser personalizados**, inclusive no Brasil, conforme descrito na seção 4.3. Nós não criamos perfis de usuários com os dados que recebemos; o tratamento de dados para anúncios é feito pelo Google, como controlador independente.
- Se você é responsável legal e quiser que apaguemos algum dado, use o contato da seção 1.

## 10. Alterações desta política

Podemos atualizar esta política. Vamos indicar a nova versão e a data de vigência no início desta página e, se a mudança for relevante (por exemplo, nova finalidade, novo compartilhamento ou mudança do controlador), vamos avisar no app. A versão anterior (1.0, de 20/11/2026) é substituída por esta.

## 11. Contato

**Bruno Vinícius Ávila Machado — Machado Digital Works**
E-mail de privacidade e encarregado: **machadodigitalworks@gmail.com**
Termos de Uso: https://brunovam.github.io/MDW-Privacy/MyMusicPDF/terms.html

---

# 🇺🇸 ENGLISH

# Privacy Policy — Estantino

**Version 2.0, effective since December 12, 2026**
(Previous version: 1.0, November 20, 2026. The Portuguese version prevails in case of conflict.)

## 1. Who we are (data controller)

The **Estantino** app (formerly MyMusicPDF; Android package `com.mymusicpdf.app`) is provided by:

- **Controller:** Bruno Vinícius Ávila Machado (individual), doing business as **Machado Digital Works**
- **Privacy contact / Data Protection Officer (Encarregado):** Bruno Vinícius Ávila Machado — **machadodigitalworks@gmail.com**

"We" means the controller above; "you" means the person using the app.

## 2. Plain-language summary

- **No account and no servers of our own.** Estantino does not ask you to register, sign in, or give an e-mail address, and we do not operate a database of user data.
- **Your sheet music stays on your device.** PDFs, annotations, setlists, notes, and settings are stored locally. We do not receive them **unless** you choose to send them through "Report a problem" (section 4.6).
- **Microphone only for the tuner.** Audio is analyzed in device memory and discarded; it is not recorded or sent.
- **Ads and subscriptions rely on third-party services** (Google AdMob, Google Play, RevenueCat) that receive some technical data (section 4).
- **You can ask us to delete** the data we hold (section 6) and exercise your rights (section 5).

## 3. Who the app is for (age)

Estantino is intended for people aged **16 or older**. It is not directed to children, and we do not knowingly collect personal data from children (under 13 for U.S. purposes; under 12 under Brazilian law). If you are a parent or guardian and believe a child gave us personal data, contact us (section 1) and we will delete it.
Users aged 16–17 should use the app with their guardians' awareness. The **Pro** subscription may only be purchased by adults (18+) or with a legal guardian's authorization.
See also section 9.

## 4. What data we process, why, and who receives it

### 4.1 Data that stays on your device

PDF scores, vector annotations, Markdown setlist notes, setlists, per-song BPM, settings, and `.mymusicpdf` packages are stored in a SQLite database in the app's private directory. Android auto-backup is disabled (`allowBackup="false"`). We **cannot access** this data. Uninstalling the app removes its private data. PDF files you keep in other folders on your device remain on your device.

### 4.2 Permissions and what they are for

| Android permission | Purpose |
|---|---|
| `RECORD_AUDIO` (microphone) | **Chromatic Tuner only**: sound is processed in memory (RAM) to compute pitch and discarded immediately. Not recorded, saved to disk, or transmitted. |
| `MANAGE_EXTERNAL_STORAGE` ("All files access"), `READ_EXTERNAL_STORAGE` (up to Android 12), `WRITE_EXTERNAL_STORAGE` (up to Android 10) | Core **document-management** function: find and index your PDF score folders, open external PDFs, **save annotations directly into the PDFs you select**, and import/export setlists. Not used for any other purpose. We do not request photo or video gallery access. |
| `INTERNET` | Load ads (free tier), validate the Pro subscription, import PDFs from public Google Drive folders **you** specify, receive app updates through Google Play, and open your e-mail app for "Report a problem" (sending is done by your e-mail app). |
| `com.android.vending.BILLING` | Pro subscription through Google Play. |
| `WAKE_LOCK` | Keep the screen on while reading, rehearsing, or performing. |
| Advertising ID (`com.google.android.gms.permission.AD_ID`) | Normal permission included by the ads SDK; lets Google AdMob use the Android advertising ID. You can **reset or delete** your advertising ID in Android settings (**Settings → Privacy → Ads**). |

### 4.3 Ads (free tier) — Google AdMob and UMP

- **What it is:** the free tier shows **Google AdMob** (Google LLC) banners outside the live-performance reader. Pro users do not see ads.
- **Data AdMob may automatically collect and share**, according to Google's documentation: IP address (which may indicate general location), interactions with the app and ads (app launches, taps, views), diagnostic and performance information (crash logs, launch time, hang rate, energy use), and device identifiers (Android advertising ID and app set ID), used to **serve ads, measure performance, run analytics and prevent fraud**.
- **Personalization:** Google may use the device's advertising ID and technical data to **personalize and measure** ads. For this processing, Google acts as an **independent controller** under the [Google Ads Controller-Controller Data Protection Terms](https://business.safety.google/adscontrollerterms/) (section 7).
- **Consent (UMP):** where the law requires consent, the app uses Google's **User Messaging Platform (UMP)** to ask for your consent before the ads SDK starts; the form appears depending on your region. Where that consent is required, you can review your choice any time in **Settings → "Subscription & Ads" section → "Ad Privacy Options"**, when that button is available. **In Brazil, this form normally does not appear, and ads may be personalized.**
- **How to limit personalization:** you can **reset or delete your advertising ID** in Android settings, at **Settings → Privacy → Ads** (Google's instructions: https://policies.google.com/technologies/ads?hl=en). Ads will still appear, but they may be less relevant. You can also **remove ads by subscribing to Pro**.
- **Responsibility:** Google processes this data under its own terms and policies. See **How Google uses information from sites or apps that use our services**: https://policies.google.com/technologies/partner-sites and **Google Privacy Policy**: https://policies.google.com/privacy.
- **Legal basis (LGPD art. 7):** your **consent**, where requested through the UMP form (art. 7, I); where consent is not requested, **legitimate interest** in serving, personalizing, and measuring ads and in fraud prevention (art. 7, IX, and art. 10), respecting your rights. *(basis to be validated by counsel)*

### 4.4 Google Drive import

- If you import PDFs from a Google Drive folder, the app accesses **only public folders** ("anyone with the link") that **you provide**, using the Google Drive API (v3) with the app's API key. **We do not use Google Sign-In, do not ask for access to your Google account, and do not read your private Drive files.**
- When importing, the app sends requests to Google (which receives, for example, your IP address and the identifiers of the requested folder/files) and downloads the PDFs to your device. Google processes this under its Privacy Policy (https://policies.google.com/privacy) and the **Google APIs Terms of Service** (https://developers.google.com/terms).
- We do not receive copies of those PDFs or the list of folders you import.
- **Copyright:** only import what you are entitled to download and use (see Terms of Use).
- **Legal basis:** performing the feature you requested (LGPD art. 7, V).

### 4.5 Pro subscription — Google Play Billing and RevenueCat

- The subscription (monthly or yearly) is charged and managed by **Google Play**. **We do not receive or store your card or payment details.**
- To validate your Pro entitlement, we use **RevenueCat, Inc.** as a processor (service provider) on our behalf. RevenueCat receives an **anonymous App User ID**, the Google Play purchase token, transaction data (product, dates, price, renewal/refund status), and basic technical information (operating system, app version, country, and language). **We do not send your name or e-mail.** See RevenueCat's policy: https://www.revenuecat.com/privacy.
- **Legal basis:** performing the subscription contract (LGPD art. 7, V).
- **Cancel and manage:** through **Google Play's Subscriptions Center** (link in app Settings); see the Terms of Use.

### 4.6 "Report a problem" feature (optional)

- You **choose** to use it. The app only opens your **e-mail app** with a pre-filled message to **machadodigitalworks@gmail.com**, and **you decide whether to send it**.
- **Contents of the e-mail:** the e-mail opens **with the PDF score attached** and with technical information in the message body: file name, source of the score reading, number of notes, measures and pages, and app version. Before sending, you can review the message, remove the attached PDF, or cancel.
- **Copyright and personal data:** send the PDF only if it is your own work, in the public domain, or you have permission to share it; avoid attaching files with third parties' personal data. Your e-mail address and the message content reach us through your e-mail provider.
- **What we use it for:** to reproduce and fix the reported issue and reply to you. We do **not** use it for advertising, **do not** sell, publish, or share it with third parties, except the e-mail provider hosting our inbox (Google, Gmail).
- **Retention:** we delete the attached PDF and technical data within **90 days** after the issue is resolved (or sooner on request).
- **Legal basis:** your **consent** when you confirm sending (LGPD art. 7, I), which you may withdraw at any time (section 5).

### 4.7 App updates

The app may check for and download updates through **Google Play** (in-app updates). Google Play processes the necessary data under Google's policies.

### 4.8 What we do NOT do

We have no user accounts and do not ask for your name, e-mail, phone, precise location, contacts, photos, or payment data. We use no first-party analytics or remote crash reporting. **We do not sell personal data.**

## 5. Your rights (Brazil LGPD, art. 18; and similar laws where applicable)

You may request, at any time and free of charge: confirmation that we process your data; access; correction; anonymization, blocking, or deletion of unnecessary, excessive, or unlawfully processed data; portability; deletion of data processed on the basis of consent; information about whom we share data with; information about the possibility of refusing consent and its consequences; and **withdrawal of consent**. You may also **file a complaint with Brazil's National Data Protection Authority (ANPD)**.
**How:** write to **machadodigitalworks@gmail.com** with the subject "Privacy — Estantino". We will respond within a reasonable time, normally within **15 days**. We may ask for information to confirm the request is yours.
**Data we do not have:** since there are no accounts, we can only locate data if you give us (a) the e-mail you used to send "Report a problem", or (b) your **anonymous RevenueCat ID**, available in **Settings → "Subscription & Ads" section → "User ID (Support / Tester Access)"**.

## 6. Retention and data deletion <a id="data-deletion"></a>

| Data | Where | How long | How to delete |
|---|---|---|---|
| App data (scores, annotations, setlists, settings) | Your device only | Until you delete it or uninstall | Delete in the app or uninstall. PDFs outside the app's private folder are yours and remain. |
| "Report a problem" e-mails (and attached PDF) | Our mailbox | Up to **90 days** after resolution | Ask by e-mail (machadodigitalworks@gmail.com). |
| Subscription and purchase history (anonymous ID, purchase token, transactions) | RevenueCat and Google Play | While the subscription is active and as needed for legal, accounting, and tax obligations and to prevent fraud, for the period required by applicable law | Ask by e-mail with your anonymous ID; we will ask RevenueCat to delete, except what the law requires to be kept. |
| Ad data (IP, advertising ID, interactions, diagnostics) | Google (AdMob) | Per Google's policy | **Reset or delete your advertising ID** in Android settings and use Google's tools (https://myaccount.google.com/). |

Some data may be kept to comply with a legal or regulatory obligation (LGPD art. 16, I), to exercise legal rights, or to prevent fraud. If we keep any, we will tell you why.

## 7. International data transfers

Google LLC (AdMob, Google Play, and Google Drive API), RevenueCat, Inc., and Google (Gmail), which hosts our e-mail inbox, may process data **outside Brazil**, including in the United States. RevenueCat states that it stores its customers' data in Amazon Web Services (AWS) data centers in the United States.

The roles of these providers, according to their data protection terms:

- **Google AdMob — independent controller.** Under the [Google Ads Controller-Controller Data Protection Terms](https://business.safety.google/adscontrollerterms/), Google and the app developer are **independent controllers** of the personal data processed in the covered services. [Google's service list](https://business.safety.google/adsservices/) includes AdMob among those services, except for specific AdMob features (Secure Signals and server-side impression-level ad revenue), which are treated as processor services under the [Google Ads Data Processing Terms](https://business.safety.google/adsprocessorterms/). For the ads shown in the app, Google therefore decides on its own how it processes the data and is responsible for that processing under its policies.
- **RevenueCat — processor.** Under RevenueCat's [Data Processing Addendum (DPA)](https://www.revenuecat.com/dpa) (effective November 2026), we are the controller and RevenueCat is a **processor**, processing subscription data only to provide the service and according to our instructions. RevenueCat may use subprocessors, listed at https://www.revenuecat.com/subprocessors, located mainly in the United States. For transfers subject to European law, the DPA provides for the European Commission's Standard Contractual Clauses (SCCs).
- **Google Play and Google Drive API:** they process the data needed for purchases and for importing public folders under Google's Privacy Policy (https://policies.google.com/privacy).

The LGPD allows international transfers of personal data in the cases listed in art. 33, including when the controller offers and demonstrates safeguards for compliance with the principles, data subject rights, and data protection regime of the law, in the form of standard contractual clauses (art. 33, II, "b"). The ANPD approved the content of these standard clauses in Resolution CD/ANPD No. 19/2024, which also requires the controller to make available to the data subject, upon request, the full text of the clauses used for the transfer. You can make this request through the contact in section 1.

## 8. Security

We use encrypted connections (HTTPS/TLS) for the services the app accesses, keep app data in the device's private storage with automatic backup disabled, and limit permissions to what is necessary. No system is 100% secure. If a security incident may cause relevant risk or harm, we will notify the ANPD and affected individuals as required by law.

## 9. Children and teenagers

- The app is **not directed to children** (see section 3).
- We do not know the age of app users (there is no registration). In the free tier, the app shows Google AdMob ads, which **may be personalized**, including in Brazil, as described in section 4.3. We do not build user profiles from the data we receive; data processing for ads is carried out by Google as an independent controller.
- If you are a legal guardian and want us to delete any data, use the contact in section 1.

## 10. Changes to this policy

We may update this policy. We will show the new version and effective date at the top of this page and, if the change is material (e.g., new purpose, new sharing, or a change of controller), we will notify you in the app. This version replaces the previous one (1.0, November 20, 2026).

## 11. Contact

**Bruno Vinícius Ávila Machado — Machado Digital Works**
Privacy and DPO e-mail: **machadodigitalworks@gmail.com**
Terms of Use: https://brunovam.github.io/MDW-Privacy/MyMusicPDF/terms.html
