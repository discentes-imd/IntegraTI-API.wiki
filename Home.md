# Projeto
O IntegraTI tem o objetivo de "bla"

As ideias iniciais do projeto são:
* Autogerência de minicursos e eventos discentes e docentes (“horizontalmente”) (exposição de temas, voluntariado de apresentadores etc), com anexo dos materiais usados no evento e talvez funções de divulgaço por e-mail;
* Organizar grupos de estudos (temporários ou não);
* Exposição de reclamações isoladas (como chamados) na infraestrutura;
* Repositório de trabalhos (sistemas, artigos etc) do curso com fácil contato aos criadores, como um portfólio avaliado pelos outros discentes usando vários critérios técnicos ou não;
* Autenticação via SIGAA;
* Área pública e área privada;
* Área para monitorias com contatos, agenda e outras informações fornecidas pelos monitores;
* FAQs para os ingressantes, ou um guia rápido do calouro;
* Publicitar agendas dos laboratórios;
* Fácil acesso a vagas de bolsas, estágios etc. vindos filtrados do bd do SIGAA.

# Implementação
A implementação será feita utilizando uma abordagem de RESTful API. Na qual [IntegraTI-API](https://github.com/discentes-imd/IntegraTI-API) fornecerá a API utilizada pela interface implementada na [IntegraTI-Web](https://github.com/discentes-imd/IntegraTI-Web).

## Tecnologias utilizadas
- Python
- Flask
- Flask-Restplus
- Flask-SQLAlchemy
- Flask-Migrate
- Flask-Script
- PyMySQL
- MySQL

### Padrões aplicados
- MVC

## Módulos
- [Eventos](https://github.com/discentes-imd/IntegraTI-API/wiki/Eventos)

## Referências
### Flask
- [The Flask Mega Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)
- [Flask tutorial](https://www.tutorialspoint.com/flask/)
- [flask tutorial oficial documentation](http://flask.pocoo.org/docs/0.12/tutorial/)
- [flask and large applications](http://flask.pocoo.org/docs/0.12/patterns/packages/)
- [Blueprints](http://flask.pocoo.org/docs/0.12/blueprints/#blueprints)
#### Flask-Restplus
- [flask-restplus](https://flask-restplus.readthedocs.io/en/stable/index.html)
- [Building beautiful restful apis using flask-swagger-ui and flask-restplus](http://michal.karzynski.pl/blog/2016/06/19/building-beautiful-restful-apis-using-flask-swagger-ui-flask-restplus/)
#### Flask-SQLAlchemy
- [one to many](http://flask-sqlalchemy.pocoo.org/2.1/models/#one-to-many-relationships)
- [many to many](http://flask-sqlalchemy.pocoo.org/2.1/models/#many-to-many-relationships)
- [many to many backref](http://stackoverflow.com/questions/25632905/flask-sqlalchemy-relationship)
- [join conditions](http://docs.sqlalchemy.org/en/latest/orm/join_conditions.html)
- [basic relationships](http://docs.sqlalchemy.org/en/latest/orm/basic_relationships.html)
- [three way many to many relationship](http://stackoverflow.com/questions/23035662/how-to-three-way-many-to-many-relationship-in-flask-sqlalchemy)
- [switching from sqlite to mysql](http://stackoverflow.com/questions/27766794/switching-from-sqlite-to-mysql-with-flask-sqlalchemy)
#### Flask-Migrate
- [flask-migrate documentation](https://flask-migrate.readthedocs.io)
#### Flask-Marshmallow
- [flask-marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/)

### MVC
- [MVC with legos and flask](https://realpython.com/blog/python/the-model-view-controller-mvc-paradigm-summarized-with-legos/)
- [Is flask a MVT?](http://stackoverflow.com/questions/8066199/is-flask-an-mvc-or-mtv)
- [MVC pattern with flask](http://stackoverflow.com/questions/12547206/flask-framework-mvc-pattern)
- [Large aplications with flask](https://www.digitalocean.com/community/tutorials/how-to-structure-large-flask-applications)
- [Flask TodoMVC tutorial](http://simplectic.com/projects/flask-todomvc/)
- [Modular application with flask](http://flask.pocoo.org/docs/0.12/blueprints/)

### Markdown
- [How to markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [How to markdown simpler](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)
- [How to table with markdown](https://help.github.com/articles/organizing-information-with-tables/)

### Git
- [Closing issues via commit](https://help.github.com/articles/closing-issues-via-commit-messages/)
- [Autolinked references and URLs](https://help.github.com/articles/autolinked-references-and-urls/)