# Central Clínica

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

Ferramenta web de arquivo único (HTML), pensada para hospitais do SUS. Não precisa de instalação nem de servidor: abre direto no navegador.

### O que tem

**📄 Gerador de Documentos**
- Receituário, Guia de Procedimento, Guia de Laboratório, Ficha de Endoscopia, Solicitação de Transfusão (STH Rev.5), APAC e LME.
- Marque vários documentos ao mesmo tempo: os dados do paciente são digitados uma única vez.
- Receituário no formato de prática clínica, com via de administração, dose, posologia e quantidade.
- Ajuste automático de fonte quando o texto ultrapassa o campo.
- Leitura de dados do paciente por imagem (OCR) ou pela **captura do AGHUse** (favorito do navegador).

**🩺 Assistentes Clínicos**
- 19 assistentes organizados por área: emergência e UTI, clínica médica e enfermaria, ambulatório e APS.
- Busca por doença ou conduta e painel de "Revisão clínica" mostrando o que foi atualizado e as fontes.

### Privacidade
- Tudo é processado no navegador. Nenhum dado de paciente é enviado a servidores.
- A captura do AGHUse usa a parte do endereço depois do `#`, que o navegador não envia ao servidor.
- A leitura por imagem baixa o leitor de texto (Tesseract.js) na primeira vez; as imagens permanecem no seu computador.

### Aviso importante
Esta ferramenta é um **apoio à decisão e à documentação**. Não substitui o julgamento clínico nem a leitura das diretrizes originais. Confira doses, diluições, contraindicações e o calendário vacinal vigente antes de prescrever. Parte dos assistentes ainda não passou pela revisão de 26/11/2026 (indicado dentro do programa).

### Como usar
Abra o `index.html` no navegador ou acesse o link da página publicada.

### Créditos
Feito pelo interno Gabriel de Alencar em conjunto com o Médico Residente em Clínica Médica Bruno Luz.
Instagram: [@gabriel.d.alencar](https://instagram.com/gabriel.d.alencar) e [@p.brunoluz](https://instagram.com/p.brunoluz)

---

## English

Single-file web tool (HTML) built for Brazilian public hospitals (SUS). No installation or server required: it opens directly in the browser.

### Features

**📄 Document Generator**
- Prescription, procedure request, lab request, endoscopy request, blood transfusion request (STH Rev.5), APAC and LME forms.
- Select several documents at once: patient data is entered only once.
- Prescription layout following clinical practice, with route, dose, posology and quantity.
- Automatic font shrinking when text exceeds a field.
- Patient data can be read from an image (OCR) or via **AGHUse capture** (browser bookmarklet).

**🩺 Clinical Assistants**
- 19 bedside assistants grouped by area: emergency and ICU, internal medicine and wards, outpatient and primary care.
- Search by disease or management topic, plus a "Clinical review" panel listing what was updated and the sources.

### Privacy
- Everything runs in the browser. No patient data is sent to any server.
- AGHUse capture uses the URL fragment (after `#`), which browsers never send to servers.
- Image reading downloads the OCR engine (Tesseract.js) on first use; images stay on your computer.

### Important notice
This tool is **decision and documentation support only**. It does not replace clinical judgment or the original guidelines. Always verify doses, dilutions, contraindications and the current vaccination schedule before prescribing. Some assistants have not yet gone through the 2026-11-26 review (flagged inside the app).

### Usage
Open `index.html` in a browser or visit the published page.

### Credits
Made by medical intern Gabriel de Alencar together with Internal Medicine resident physician Bruno Luz.
Instagram: [@gabriel.d.alencar](https://instagram.com/gabriel.d.alencar) and [@p.brunoluz](https://instagram.com/p.brunoluz)
