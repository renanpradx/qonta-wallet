# Qripta — sua conta à prova do futuro

**Q** de quântico + **conta**: carteira Web3 não-custodial protegida por
criptografia híbrida pós-quântica.

## O que funciona hoje

- Criação de conta com validação real de formato: CPF (dígito
  verificador), DDD/celular, e-mail, maioridade e força de senha
- Frase-semente de 24 palavras com confirmação, derivando endereços reais
  de Ethereum, Base, Solana e Bitcoin (SegWit)
- Cofre híbrido: PBKDF2 (600 mil iterações) + envelope X25519/ML-KEM-768
  via HKDF + AES-256-GCM, backup assinado com ML-DSA-65
- Transferências mainnet nas quatro redes (ETH e ERC-20, SOL e SPL, BTC
  via PSBT), saldos e cotações ao vivo, QR de recebimento
- Bloqueio/desbloqueio com senha e importação por backup ou frase

As chaves nascem e ficam no dispositivo do usuário: nenhum servidor vê
chave privada ou frase-semente.

## Em integração (depende de parceiros regulados)

- Cartão bandeirado (exige bandeira + emissor/BIN sponsor licenciado)
- Pix para contas do mesmo CPF (exige PSP/instituição de pagamento
  regulada pelo Banco Central e KYC completo)

Esses itens são apresentados na aplicação como roadmap, não como funções
ativas.

## Avisos

- A validação de conta confirma formato e dígitos, não identidade.
- Software não auditado: use valores pequenos e guarde frase-semente e
  backup cifrado com segurança máxima.

## Como rodar

Abra `index.html` em qualquer navegador moderno. Sem build, sem servidor.
