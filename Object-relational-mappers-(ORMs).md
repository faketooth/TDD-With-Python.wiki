<div class="col-md-8">
<h1>Object-relational mappers (ORMs)</h1>
<p>An object-relational mapper (ORM) is a code library that automates the
transfer of data stored in relational databases tables into objects that
are more commonly used in application code.</p>
<h2>Why are ORMs useful?</h2>
<p>ORMs provide a high-level abstraction upon a
<a href="/databases.html">relational database</a> that allows a developer to write
Python code instead of SQL to create, read, update and delete data and
schemas in their database. Developers can use the programming language they
are comfortable with to work with a database instead of writing SQL
statements or stored procedures.</p>
<p>For example, without an ORM a developer would write the following SQL
statement to retrieve every row in the USERS table where the
<code>zip_code</code> column is 94107:</p>
<div class="highlight"><pre>SELECT * FROM USERS WHERE zip_code=94107;
</pre></div>
<p>The equivalent Django ORM query would instead look like the following Python
code:</p>
<div class="highlight"><pre># obtain everyone in the 94107 zip code and assign to users variable
users = Users.objects.filter(zip_code=94107)
</pre></div>
<p>The ability to write Python code instead of SQL can speed up web application
development, especially at the beginning of a project. The potential
development speed boost comes from not having to switch from Python code
into writing declarative paradigm SQL statements. While some software
developers may not mind switching back and forth between languages, it's
typically easier to knock out a prototype or start a web application using
a single programming language.</p>
<p>ORMs also make it theoretically possible to switch an application between
various relational databases. For example, a developer could use SQLite for
local development and MySQL in production. A production application could
be switched from MySQL to PostgreSQL with minimal code modifications.</p>
<p>In reality however, it's best to use the same database for local development
as is used in production. Otherwise unexpected errors could hit in production
that were not seen in a local development environment. Also, it's rare that
a project would switch from one database in production to another one unless
there was a pressing reason.</p>
<div class="well see-also">
While you're learning about ORMs you should also read up on
<a href="/deployment.html">deployment</a> and check out the
<a href="/application-dependencies.html">application dependencies</a> page.
</div>
<h2>Do I have to use an ORM for my web application?</h2>
<p>Python ORM libraries are not required for accessing relational
databases. In fact, the low-level access is typically provided by another
library called a <em>database connector</em>, such as
<a href="http://initd.org/psycopg/">psycopg</a> (for PostgreSQL)
or <a href="https://pypi.python.org/pypi/MySQL-python/1.2.5">MySQL-python</a> (for
MySQL). Take a look at the table below which shows how ORMs can work with
different web frameworks and connectors and relational databases.</p>
<p><img src="http://www.fullstackpython.com/theme/img/orm-examples.png" width="100%" alt="Examples of how varying Python ORMs can work with different connectors and backends." class="technical-diagram"></p>
<p>The above table shows for example that SQLAlchemy can work with varying
web frameworks and database connectors. Developers can also use ORMs without
a web framework, such as when creating a data analysis tool or a batch
script without a user interface.</p>
<h2>What are the downsides of using an ORM?</h2>
<p>There are numerous downsides of ORMs, including</p>
<ol>
<li>Impedance mismatch</li>
<li>Potential for reduced performance</li>
<li>Shifting complexity from the database into the application code</li>
</ol>
<h3>Impedance mismatch</h3>
<p>The phrase "impedance mismatch" is commonly used in conjunction with ORMs.
Impedance mismatch is a catch-all term for the difficulties that occur when
moving data between relational tables and application objects. The gist
is that the way a developer uses objects is different from how data is
stored and joined in relational tables.</p>
<p><a href="http://www.agiledata.org/essays/impedanceMismatch.html">This article on ORM impedance mismatch</a>
does a solid job of explaing what the concept is at a high level and
provides diagrams to visualize why the problem occurs.</p>
<h3>Potential for reduced performance</h3>
<p>One of the concerns that's associated with any higher-level abstraction or
framework is potential for reduced performance. With ORMs, the performance
hit comes from the translation of application code into a corresponding SQL
statement which may not be tuned properly.</p>
<p>ORMs are also often easy to try but difficult to master. For example, a
beginner using Django might not know about the
<a href="https://docs.djangoproject.com/en/1.8/ref/models/querysets/#select-related"><code>select_related()</code> function</a>
and how it can improve some queries' foreign key relationship performance.
There are dozens of performance tips and tricks for every ORM. It's possible
that investing time in learning those quirks may be better spent just
learning SQL and how to write stored procedures.</p>
<p>There's a lot of hand-waving "may or may not" and "potential for" in this
section. In large projects ORMs are good enough for roughly 80-90% of use
cases but in 10-20% of a project's database interactions there can be
major performance improvements by having a knowledgeable database
administrator write tuned SQL statements to replace the ORM's generated
SQL code.</p>
<h3>Shifting complexity from the database into the app code</h3>
<p>The code for working with an application's data has to live somewhere. Before
ORMs were common, database stored procedures were used to encapsulate the
database logic. With an ORM, the data manipulation code instead lives within
the application's Python codebase. The addition of data handling logic in the
codebase generally isn't an issue with a sound application design, but it does
increase the total amount of Python code instead of splitting code between
the application and the database stored procedures.</p>
<h2>Python ORM Implementations</h2>
<p>There are numerous ORM implementations written in Python, including</p>
<ol>
<li><a href="https://docs.djangoproject.com/en/1.8/topics/db/">The Django ORM</a></li>
<li><a href="http://www.sqlalchemy.org/">SQLAlchemy</a></li>
<li><a href="https://peewee.readthedocs.org/en/latest/">Peewee</a></li>
<li><a href="http://ponyorm.com/">PonyORM</a></li>
<li><a href="http://sqlobject.org/">SQLObject</a></li>
</ol>
<p>There are other ORMs, such as Canonical's
<a href="https://storm.canonical.com/">Storm</a>, but most of them do not appear to
currently be under active development. Learn more about the major active
ORMs below.</p>
<h3>Django's ORM</h3>
<p>The <a href="/django.html">Django</a> web framework comes with
its own built-in object-relational mapping module, generally referred to
as "the Django ORM" or "Django's ORM".</p>
<p><a href="https://docs.djangoproject.com/en/dev/topics/db/">Django's ORM</a> works well
for simple and medium-complexity database operations. However, there are often
complaints that the ORM makes complex queries much more complicated than
writing straight SQL or using <a href="http://www.sqlalchemy.org/">SQLAlchemy</a>.</p>
<p>It's technically possible to drop down to SQL but it ties the queries to a
specific database implementation. The ORM is coupled closely with Django so
replacing the default ORM with SQLAlchemy is currently a hack workaround. Note
though that some of the Django core committers believe it is only a matter of
time before the default ORM is replaced with SQLAlchemy. It will be a large
effort to get that working though so it's likely to come in
<a href="https://github.com/makaimc/fullstackpython.com/issues/48">Django 1.9 or later</a>.</p>
<p>Since the majority of Django projects are tied to the default ORM, it's best to
read up on advanced use cases and tools for doing your best work within the
existing framework.</p>
<h3>SQLAlchemy</h3>
<p><a href="http://www.sqlalchemy.org/">SQLAlchemy</a> is a well-regarded
Python ORM because it gets the abstraction level "just right" and
seems to make complex database queries easier to write than the Django
ORM in most cases. SQLAlchemy is typically used with Flask as the database
ORM via the <a href="https://pythonhosted.org/Flask-SQLAlchemy/">Flask-SQLAlchemy</a>
extension.</p>
<h3>Peewee</h3>
<p><a href="https://peewee.readthedocs.org/en/latest/">Peewee</a> is a Python ORM
written to be
"<a href="http://charlesleifer.com/blog/the-case-for-peewee-small-hackable-and-fun/">simpler, smaller and more hackable</a>"
than SQLAlchemy. The analogy used by the core Peewee author is that Peewee
is to SQLAlchemy as SQLite is to PostgreSQL. An ORM does not have to work
for every exhaustive use case in order to be useful.</p>
<h3>Pony</h3>
<p><a href="http://ponyorm.com/">Pony ORM</a> is another Python ORM with a slight twist in
its licensing model. The project is multi-licensed. Pony is free for use
on open source projects but has a
<a href="http://ponyorm.com/license-and-pricing.html">commercial license</a> that
is required for commercial projects. The license is a one-time payment
and does not necessitate a recurring fee.</p>
<h3>SQLObject</h3>
<p><a href="http://sqlobject.org/">SQLObject</a> is an ORM that has been under active
open source development since
<a href="http://sqlobject.org/News1.html#sqlobject-0-5">before 2003</a>.</p>
<h2>Schema migrations</h2>
<p>Schema migrations, for example when you need to add a new column to an
existing table in your database, are not technically part of ORMs. However,
since ORMs typically lead to a hands-off approach to the database (at the
developers peril in many cases), libraries to perform schema migrations
often go hand-in-hand with Python ORM usage on web application projects.</p>
<p>Database schema migrations are a complex topic and deserve their own page.
For now, we'll lump schema migration resources under ORM links below.</p>
<h3>General ORM resources</h3>
<ul>
<li>
<p>There's also a detailed overview of <a href="http://www.agiledata.org/essays/mappingObjects.html">what ORMs are</a>
on another page of the website.</p>
</li>
<li>
<p>This <a href="https://github.com/sloria/PythonORMSleepy">example GitHub project</a>
implements the same Flask application with several different ORMs:
SQLAlchemy, Peewee, MongoEngine, stdnet and PonyORM.</p>
</li>
<li>
<p>Martin Fowler addresses the
<a href="http://martinfowler.com/bliki/OrmHate.html">ORM hate</a>
in an essay about how ORMs are often misused but that they do provide
benefits to developers.</p>
</li>
<li>
<p>If you're confused about the difference between a connector, such as
MySQL-python and an ORM like SQLAlchemy, read this
<a href="http://stackoverflow.com/questions/2550292/purpose-of-sqlalchemy-over-mysqldb">StackOverflow answer</a>
on the topic.</p>
</li>
</ul>
<h3>Django ORM resources</h3>
<ul>
<li>
<p><a href="http://www.dabapps.com/blog/django-models-and-encapsulation/">Django models, encapsulation and data integrity</a>
is a detailed article by Tom Christie on encapsulating Django models for
data integrity.</p>
</li>
<li>
<p><a href="http://django-debug-toolbar.readthedocs.org/en/1.2/">Django Debug Toolbar</a>
is a powerful Django ORM database query inspection tool. Highly recommended
during development to ensure you're writing reasonable query code.
<a href="http://mtford.co.uk/blog/2/">Django Silk</a> is another inspection tool and
has capabilities to do more than just SQL inspection.</p>
</li>
<li>
<p><a href="http://reinout.vanrees.org/weblog/2014/05/06/making-faster.html">Making a specific Django app faster</a>
is a Django performance blog post with some tips on measuring performance
and optimizing based on the measured results.</p>
</li>
<li>
<p><a href="https://speakerdeck.com/alex/why-i-hate-the-django-orm">Why I Hate the Django ORM</a>
is Alex Gaynor's overview of the bad designs decisions, some of which he
made, while building the Django ORM.</p>
</li>
<li>
<p><a href="https://speakerdeck.com/craigkerstiens/going-beyond-django-orm-with-postgres">Going Beyond Django ORM with Postgres</a>
is specific to using PostgreSQL with Django.</p>
</li>
<li>
<p><a href="http://www.calazan.com/migrating-django-app-from-mysql-to-postgresql/">Migrating a Django app from MySQL to PostgreSQL</a>
is a quick look at how to move from MySQL to PostgreSQL. However, my guess
is that any Django app that's been running for awhile on one
<a href="/databases.html">relational database</a> will require a lot more work to
port over to another backend even with the power of the ORM.</p>
</li>
<li>
<p><a href="http://blog.kevinastone.com/django-model-descriptors.html">Django Model Descriptors</a>
discusses and shows how to incorporate business logic into Django models
to reduce complexity from the views and make the code easier to reuse across
separate views.</p>
</li>
<li>
<p><a href="http://treyhunner.com/2014/03/migrating-to-django-1-dot-7/">Supporting both Django 1.7 and South</a>
explains the difficulty of supporting Django 1.7 and maintaining South
migrations for Django 1.6 then goes into how it can be done.</p>
</li>
<li>
<p><a href="https://www.calazan.com/adding-basic-search-to-your-django-site/">Adding basic search to your Django site</a>
shows how to write generic queries that'll allow you to provide site
search via the Django ORM without relying on another tool like
ElasticSearch. This is great for small sites before you scale them up with
a more robust search engine.</p>
</li>
<li>
<p><a href="https://www.wellfireinteractive.com/blog/using-django-proxy-models">How to use Django's Proxy Models</a>
is a solid post on a Django ORM concept that doesn't frequently get a lot
of love or explanation.</p>
</li>
<li>
<p><a href="http://tech.marksblogg.com/django-admin-logins.html">Tightening Django Admin Logins</a>
shows you how to log authentication failures, create an IP addresses white
list and combine fail2ban with the authentication failures list.</p>
</li>
<li>
<p><a href="https://realpython.com/blog/python/django-migrations-a-primer/">Django Migrations - a Primer</a>
takes you through the new migrations system integrated in the Django core as of Django 1.7, looking specifically at a solid workflow that you can use for creating and applying migrations.</p>
</li>
<li>
<p><a href="https://markusholtermann.eu/2014/09/django-17-database-migrations-done-right/">Django 1.7: Database Migrations Done Right</a>
explains why South was not directly integrated into Django, how migrations
are built and shows how backwards migrations work.</p>
</li>
<li>
<p><a href="http://www.rkblog.rk.edu.pl/w/p/squashing-and-optimizing-migrations-django/">Squashing and optimizing migrations in Django</a>
shows a simple example with code for how to use the migrations integrated
into Django 1.7.</p>
</li>
</ul>
<h3>SQLAlchemy resources</h3>
<ul>
<li>
<p>If you're interested in the differences between SQLAlchemy and the Django
ORM I recommend reading
<a href="http://lucumr.pocoo.org/2011/7/19/sqlachemy-and-you/">SQLAlchemy and You</a>
by Armin Ronacher.</p>
</li>
<li>
<p>There is an entire chapter in the
<a href="http://aosabook.org/en/sqlalchemy.html">Architecture of Open Source Applications book on SQLAlchemy </a>.
The content is detailed and well worth reading to understand what's
happening under the covers.</p>
</li>
<li>
<p><a href="http://www.pythoncentral.io/sqlalchemy-vs-orms/">SQLAlchemy vs Other ORMs</a>
provides a detailed comparison of SQLAlchemy against alternatives.</p>
</li>
<li>
<p>Most Flask developers use SQLAlchemy as an ORM to relational databases.
If you're unfamiliar with SQLAlchemy questions will often come up such as
<a href="http://stackoverflow.com/questions/4201455/sqlalchemy-whats-the-difference-between-flush-and-commit">what's the difference between flush and commit?</a>
that are important to understand as you build out your app.</p>
</li>
</ul>
<h3>Peewee resources</h3>
<ul>
<li>
<p><a href="http://charlesleifer.com/blog/managing-database-connections-with-peewee/">Managing database connections with Peewee</a>
explains the connection pool and ExecutionContext of the ORM.</p>
</li>
<li>
<p><a href="http://charlesleifer.com/blog/dear-diary-an-encrypted-command-line-diary-with-python/">An encrypted command-line diary with Python</a>
is an awesome walkthrough explaining how to use SQLite, SQLCipher and
Peewee to create an encrypted file with your contents, diary or otherwise.</p>
</li>
<li>
<p>The <a href="http://docs.peewee-orm.com/en/latest/peewee/quickstart.html">official Peewee quickstart documentation</a>
along with the
<a href="http://docs.peewee-orm.com/en/latest/peewee/example.html">example Twitter clone app</a>
will walk you through the ins and outs of your first couple Peewee-powered
projects.</p>
</li>
<li>
<p><a href="http://charlesleifer.com/blog/shortcomings-in-the-django-orm-and-a-look-at-peewee-a-lightweight-alternative/">Shortcomings in the Django ORM and a look at Peewee</a>
from the author of the Peewee ORM explains how some of the design
decisions made in Peewee were in reaction to parts of the Django ORM
that didn't work so well in practice.</p>
</li>
<li>
<p><a href="http://charlesleifer.com/blog/how-to-make-a-flask-blog-in-one-hour-or-less/">How to make a Flask blog in one hour or less</a>
is a well written tutorial that uses the
<a href="https://peewee.readthedocs.org/en/latest/">Peewee ORM</a> instead of
SQLAlchemy for the blog back end.</p>
</li>
</ul>
<h3>Pony ORM resources</h3>
<ul>
<li>
<p><a href="http://jakeaustwick.me/why-you-should-give-ponyorm-a-chance/">Why you should give Pony ORM a chance</a>
explains some of the benefits of Pony ORM that make it worth trying out.</p>
</li>
<li>
<p><a href="http://www.blog.pythonlibrary.org/2014/07/21/python-101-an-intro-to-pony-orm/">An intro to Pony ORM</a>
shows the basics of how to use the library, such as creating databases
and manipulating data.</p>
</li>
<li>
<p>The Pony ORM author explains on a Stack Overflow answer
<a href="http://stackoverflow.com/questions/16115713/how-pony-orm-does-its-tricks">how Pony ORM works behind the scenes</a>.
Worth a read whether or not you're using the ORM just to find out how
some of the magic coding works.</p>
</li>
</ul>
<h3>SQLObject resources</h3>
<ul>
<li>
<p>This post on
<a href="http://www.andypatterns.com/index.php/blog/object_relational_mapping_pattern_-_using_sqlobj/">Object-Relational Mapping with SQLObject</a>
explains the concept behind ORMs and shows the Python code for how they
can be used.</p>
</li>
<li>
<p>Ian Bicking presented on SQLObject back in 2004 with a talk on
<a href="http://www.ianbicking.org/docs/sqlobject-presentation/sqlobject-and-database-programming.html">SQLObject and Database Programming in Python</a>.</p>
</li>
</ul>

<div class="row">
<div class="col-md-4">

</div>
<div class="col-md-4">

</div>
<div class="col-md-4">

</div>
</div><div id="mc_embed_signup">
<form action="//mattmakai.us2.list-manage.com/subscribe/post?u=b7e774f0c4f05dcebbfee183d&amp;id=b22335388d" method="post" id="mc-embedded-subscribe-form" name="mc-embedded-subscribe-form" class="validate" target="_blank" novalidate="">
<div id="mc_embed_signup_scroll">


</div>
</form>
</div>
</div>


-------------------------

Reference:

* [Object-relational mappers (ORMs)](http://www.fullstackpython.com/object-relational-mappers-orms.html)