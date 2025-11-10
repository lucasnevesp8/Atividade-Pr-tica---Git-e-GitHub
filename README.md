1. Introdução

1. O que é CI/CD e por que é importante?
CI/CD significa Continuous Integration (Integração Contínua) e Continuous Delivery/Deployment (Entrega/Implantação Contínua).
Essas práticas garantem que o código seja testado e integrado automaticamente a cada mudança, ajudando a identificar erros cedo, evitar retrabalho e manter o software sempre em estado funcional.

2. Em qual pasta os workflows do GitHub ficam armazenados?
Os workflows ficam na pasta:

.github/workflows/


Cada arquivo YAML dentro dessa pasta define um pipeline de automação.

2. Mão na Massa

Etapa 1 – Repositório e arquivo principal

Criado o repositório ci-cd-teste.

Adicionado o arquivo main.py com o conteúdo:

print("Hello CI/CD!")


Commit e push realizados com sucesso.

Etapa 2 – Workflow criado em .github/workflows/teste.yml
Arquivo configurado para rodar automaticamente a cada push na branch main e executar o script main.py.

Etapa 3 – Verificando o pipeline

No log do GitHub Actions aparece a execução de cada etapa (checkout, configuração do Python e execução do script).
No final, o log exibe:

Hello CI/CD!


Ao alterar o código e fazer um novo push, o GitHub Actions executa novamente o pipeline automaticamente.

Etapa 4 – Testes automatizados (extra)

Criado o arquivo test_sample.py com o teste:

def test_soma():
    assert 1 + 1 == 2


Adicionado ao workflow os comandos para instalar pytest e executar os testes automaticamente.

Se um teste falhar, o pipeline é interrompido e o status muda para Failed, indicando erro no código.

4. Encerramento e Discussão

1. Como o GitHub Actions ajuda a detectar erros cedo?
Porque ele executa automaticamente testes e verificações a cada push, identificando falhas de código antes que cheguem à produção.

2. Quais seriam exemplos reais de CI/CD em projetos web ou mobile?

Testes automáticos de APIs e builds de aplicativos.

Publicação automática de novas versões em servidores web, App Store ou Google Play.

3. Como o deploy automático poderia ser feito a partir deste pipeline?
Bastaria adicionar um novo job ao workflow para realizar o deploy — por exemplo, enviando os arquivos para um servidor, serviço em nuvem (AWS, Azure, Vercel, etc.) ou contêiner Docker após os testes passarem.
