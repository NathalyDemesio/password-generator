# 🔐 Gerador de Senhas Aleatórias (CLI)

Gerador de senhas fortes e aleatórias desenvolvido em Python para execução no terminal, permitindo personalizar a quantidade de caracteres combinando letras, números e símbolos especiais.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## 📋 Sobre o Projeto

Projeto desenvolvido para praticar criação de funções com parâmetros padrão, manipulação de strings, laços de repetição (`for`), validação de entrada do usuário e uso das bibliotecas nativas `random` e `string` do Python.

### ✨ Funcionalidades
- **Tamanho Personalizável:** O usuário define exatamente quantos dígitos deseja na senha gerada (com valor padrão configurado para `8` caracteres na função).
- **Alta Complexidade:** Combina letras maiúsculas e minúsculas (`string.ascii_letters`), números (`string.digits`) e caracteres especiais (`string.punctuation`).
- **Validação de Entrada:** Verifica se o valor informado pelo usuário é numérico (`isdigit()`) antes de gerar a senha.
