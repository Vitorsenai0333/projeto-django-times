# Projeto Django – Guia Completo do Desenvolvimento

Este projeto foi desenvolvido com o objetivo de aprender e aplicar os conceitos básicos do framework Django, desde a configuração inicial do ambiente até a execução de um sistema funcional com exibição de dados.

---

## 1. Criação do Ambiente Virtual

O primeiro passo foi a criação de um ambiente virtual para isolar as dependências do projeto:

```bash
python -m venv venv
```

Após a criação, o ambiente foi ativado:

**Windows:**

```bash
venv\Scripts\activate
```

---

## 2. Instalação do Django

Com o ambiente virtual ativo, foi realizada a instalação do Django:

```bash
pip install django
```

---

## 3. Criação do Projeto Django

O projeto foi criado com o seguinte comando:

```bash
django-admin startproject nome_do_projeto
```

Em seguida, foi acessada a pasta do projeto:

```bash
cd nome_do_projeto
```

---

## 4. Execução Inicial do Servidor

Para verificar se tudo estava funcionando corretamente, o servidor foi iniciado:

```bash
python manage.py runserver
```

E acessado no navegador:

```
http://127.0.0.1:8000/
```

---

## 5. Criação da Aplicação

Foi criada uma aplicação dentro do projeto:

```bash
python manage.py startapp nome_da_app
```

A aplicação foi adicionada no arquivo `settings.py`:

```python
INSTALLED_APPS = [
    ...
    'nome_da_app',
]
```

---

## 6. Criação do Modelo (Model)

Foi definido um modelo no arquivo `models.py`, representando os dados que seriam armazenados no banco de dados.

Após isso, foram executados os comandos para criar e aplicar as migrações:

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 7. Criação do Superusuário

Para acessar o painel administrativo do Django, foi criado um superusuário:

```bash
python manage.py createsuperuser
```

---

## 8. Registro no Admin

O modelo criado foi registrado no arquivo `admin.py` para permitir sua visualização no painel administrativo:

```python
from django.contrib import admin
from .models import SeuModelo

admin.site.register(SeuModelo)
```

---

## 9. Criação das Views

Foram criadas views no arquivo `views.py` para exibir as informações no navegador.

Essas views são responsáveis por processar as requisições e retornar respostas ao usuário.

---

## 10. Configuração das URLs

As rotas foram configuradas no arquivo `urls.py`, conectando as URLs às views criadas.

---

## 11. Criação de Templates (HTML)

Foram criados arquivos HTML para renderizar as informações no navegador, permitindo a visualização dos dados de forma organizada.

---

## 12. Funcionalidades Implementadas

O sistema permite:

* Exibir dados cadastrados no banco
* Navegar entre páginas através de rotas
* Utilizar o painel administrativo do Django

**Observação:**
A funcionalidade de exclusão de dados (delete) foi propositalmente não implementada neste projeto.

---

## 13. Execução do Projeto

Para rodar o projeto localmente:

```bash
python manage.py runserver
```

Acesse no navegador:

```
http://127.0.0.1:8000/
```

---

## Conclusão

Este projeto cobre todo o processo inicial de desenvolvimento com Django, incluindo:

* Configuração do ambiente
* Criação do projeto e aplicação
* Modelagem de dados
* Migrações
* Interface administrativa
* Criação de rotas e views
* Renderização de templates

Servindo como base sólida para projetos mais avançados no futuro.
