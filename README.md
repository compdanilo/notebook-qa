# notebook-qa

Repositório de estudos e práticas em Quality Assurance.

## Conteúdo

- Casos de teste (manuais e automatizados)
- Scripts de automação com Selenium WebDriver (Python)
- Validação de dados com SQL e Postman
- Modelos de bug report

## Como executar os testes automatizados

```bash
git clone https://github.com/compdanilo/notebook-qa.git
cd notebook-qa/automacao

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
pytest test_login.py -v
