# 🛡️ Atividade Prática de Computação Forense - Semana 4  
**Academia do Hacker Ético - IFRN Campus Currais Novos**

Esta documentação resume a atividade prática da **Semana 4** da *Academia do Hacker Ético* do **Instituto Federal do Rio Grande do Norte – Campus Currais Novos**, focada em **Análise e Extração de Partições** de uma imagem de disco (`icf_imagem_4av.raw`).  
A atividade foi concluída com sucesso, **alcançando a nota máxima (10,0 / 10,0 - 100%)**.

O trabalho envolveu o uso de ferramentas forenses no ambiente **Kali Linux**, como `sha256sum`, `tar`, `fdisk -l`, `dcfldd` e `file`, garantindo a **integridade da evidência digital** e a **análise completa da estrutura da mídia**.

📦 **Download da Imagem Original:**  
🔗 [icf02.tgz](https://ead.eha.com.br/icf/icf02.tgz)

---

## 🚀 Detalhes da Atividade

| Item | Descrição |
|------|------------|
| **Tema** | Computação Forense - Análise de Imagem de Disco e Extração de Partições |
| **Ambiente** | Kali Linux |
| **Status da Avaliação** | Finalizada |
| **Nota** | 10,00 / 10,00 (100,00%) |
| **Duração** | 7 minutos e 26 segundos |
| **Ferramentas-Chave** | `fdisk -l`, `dcfldd`, `sha256sum`, `file` |

---

## 🧩 I. Verificação de Integridade (Questões 01 e 02)

A integridade do arquivo compactado (`icf02.tgz`) e do arquivo de imagem (`icf_imagem_4av.raw`) foi verificada usando o **hash SHA-256**.

| Questão | Descrição | Comando | Resultado (SHA-256) |
|----------|------------|----------|----------------------|
| **Q01** | Hash do arquivo compactado `icf02.tgz` | `sha256sum /home/kali/Desktop/icf02.tgz` | `a4be642f50c77d7e2dbe000595aa516d66a374356b5a0d182c2dac1257c662b8` |
| **Q02** | Hash do arquivo de imagem após descompactação | `tar -xvzf icf02.tgz` <br> `sha256sum icf_imagem_4av.raw` | `71a199c984da9e29bcae9ccbf9878b908bdf8ad487b61cc2d21f80baa1a135de` |

---

## 🧮 II. Análise da Estrutura da Mídia (Questões 03, 04 e 05)

O comando abaixo foi utilizado para identificar as partições dentro da imagem de disco:

```bash
fdisk -l icf_imagem_4av.raw
Dispositivo	Início (Setor)	Fim (Setor)	Setores	Tamanho	Tipo
icf_imagem_4av.raw1	2048	12287	10240	5M	W95 FAT32 (LBA)
icf_imagem_4av.raw2	12288	32767	20480	10M	Linux
icf_imagem_4av.raw3	32768	63487	30720	15M	HPFS/NTFS/exFAT
icf_imagem_4av.raw4	63488	102847	39360	20M	Linux
   ```

💾 III. Extração e Hash de Partições (Questões 06 a 09)

O comando dcfldd foi utilizado para extrair cada partição individualmente e gerar o hash SHA-256 para garantir a integridade dos arquivos extraídos.

```Questão	Partição	Comando Executado	Hash SHA-256

Q06	Partição 2 (particao02.raw)	dcfldd if=icf_imagem_4av.raw of=particao02.raw bs=512 skip=12288 count=20480	a067a25da7fa73207aa1b078edcd4738ee9dfa035dd7b4b779cfdcf3ea718417
Q07	Partição 1 (particao01.raw)	dcfldd if=icf_imagem_4av.raw of=particao01.raw bs=512 skip=2048 count=10240	eddcbe2109abf92791976bd762a6bd050e06d0326d4950fc07b870ad1b1609ae
Q08	Partição 3 (particao03.raw)	dcfldd if=icf_imagem_4av.raw of=particao03.raw bs=512 skip=32768 count=30720	3358858ff435142862fd27a5b3ef0c51aac17bb78a64240f0148e302e6a7ca50
Q09	Partição 4 (particao04.raw)	dcfldd if=icf_imagem_4av.raw of=particao04.raw bs=512 skip=63488 count=39360	f45c41ca6fcbe84116fa8999e7ec0ee4f23e9d72a85c87aae01b417c61c14a
```

🧠 IV. Identificação do Sistema de Arquivos (Questão 10)
bash
Copiar código
file particao04.raw
📄 Resultado:
Linux rev 1.0 ext4 filesystem data

✅ Q10: Sistema de arquivos → Linux rev 1.0 ext4

🔑 Conclusão

Esta atividade demonstrou a aplicação prática dos principais procedimentos da Computação Forense, desde:

a manutenção da cadeia de custódia (verificação de hash),

a análise estrutural da mídia (fdisk),

até a extração segmentada e validação de partições (dcfldd).

O exercício reforça as boas práticas periciais, essenciais para a atuação em Cibersegurança, Análise Forense Digital e Investigações de Incidentes.

📘 Autor: Madison Santos Oliveira

🎓 Instituição: Instituto Federal do Rio Grande do Norte – Campus Currais Novos

🔒 Disciplina: Perícia Forense Computacional

🧑‍💻 Programa: Academia do Hacker Ético

🌐 Arquivo Original: https://ead.eha.com.br/icf/icf02.tgz
