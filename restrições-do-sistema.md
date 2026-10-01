# Restrições do Sistema 

## 1. Limite de 5000 inscritos 
O recinto do evento tem uma capacidade máxima. O sistema tem que limitar as inscrições exatamente nas 5000 vagas e barrar automaticamente qualquer tentativa depois de atingir esse número.
**Impacto nos RNF: **Define a necessidade de controle de concorrência e escalabilidade.
## 2. Picos de Acesso e Resultados em Tempo Real 
Durante a abertura das inscrições e ao longo do evento, estarão milhares de pessoas a acessar ao site ao mesmo tempo. A consulta das tabelas e resultados dos torneios tem de carregar sem atrasos (máximo 2 segundos) e o servidor não pode ir abaixo. 
**Impacto nos RNF: **Define os requisitos de desempenho, tempo de resposta e disponibilidade. 
##3. Login Obrigatório da Universidade (SSO) 
Os alunos e funcionários têm que entrar com a conta da Universidade para comprovar que pertencem à instituição e ter direito à inscrição gratuita. 
**Impacto nos RNF: **Definir os requisitos de autenticação e integração com sistemas externos. 
## 4. Pagamentos para Participantes Externos
 O pessoal de fora da Universidade tem que pagar a inscrição. O sistema tem que se ligar a métodos de pagamento conhecidos em Portugal (MB WAY, Multibanco e Cartão).
**Impacto nos RNF: **Definir os requisitos de integração financeira e segurança no processamento. 
## 5. Segurança dos Dados e RGPD
 Como vamos guardar nomes, e-mails e gerenciar pagamentos, o site tem de usar ligação segura (HTTPS) e cumprir as regras do RGPD. Não podemos guardar dados de cartões em nossos servidores.
 **Impacto nos RNF: **Define os requisitos de segurança, criptografia e privacidade.
## 6. Funcionar bem no Telemóvel (Responsive)
 No dia do evento, a malta vai usar o celular para mostrar o QR Code na entrada e para ver os resultados dos torneios. O site tem que ser otimizado para telas pequenas.
**Impacto no RNF: **Defina os requisitos de usabilidade e portabilidade. 
## 7. Prazo Fixo (Ano de 2026) 
O software é para um evento presencial com dados marcados em 2026. Tem que ser tudo testado e pronto para funcionar antes do evento começar, caso contrário o sistema perde a utilidade.
**Impacto no RNF: **Defina uma restrição temporal do projeto.