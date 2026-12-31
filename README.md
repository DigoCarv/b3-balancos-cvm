# Balanços e fundos imobiliários da B3 (dados abertos da CVM)

Bases geradas automaticamente a partir dos Dados Abertos da CVM (DFP, ITR, FCA, FRE e informes de FII) e do cadastro
público de fundos da B3, usadas pelo aplicativo B3 + Opções.

- `manifesto.json`: data da última conferência, nome, tamanho e sha256 das bases atuais.
- `fundamentos-*.json.gz`: balanços das empresas. Os nomes mudam a cada versão.
- `fiis-*.json.gz`: informes e proventos dos fundos imobiliários (sem preços nem volume da B3).

Fonte dos dados: CVM, https://dados.cvm.gov.br, e cadastro público de fundos da B3. São dados públicos, reorganizados por
este projeto, sem vínculo com a CVM ou com a B3 e sem garantia: podem conter erros ou atraso. Não é recomendação de investimento.
