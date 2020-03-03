Maak bar controller aan
```

php bin/console make:controller

__toString function entity file

 public function __toString()
    {
        return(string)$this->get#();
    }
```

Bar/kok controller
Zet daarna deze code in de controller

```

  /**
     * @Route("/bar", name="bar")
     */
    public function index()
    {
        $bar = $this->getDoctrine()->getRepository(Bestelling::class)->findAll();

        return $this->render('bar/index.html.twig', [
            'controller_name' => 'BarController',
            'bar' => $bar,
        ]);
    }
```

Twig
Plaats dit in de twig file
```

{% extends 'base.html.twig' %}

{% block title %}Hello BarController!{% endblock %}

{% block body %}
    <table class="table">
        <tbody>
        <th>Id</th>
        <th>menuitem</th>
        <th>afgehandelt</th>
    {% for bar in bar %}
    {% if bar.menuitem.subgerecht.gerecht == 'hapjes'%}

        <tr>
            <td>{{ bar.id }}</td>
            <td>{{ bar.menuitem }}</td>
            <td>
                <a href="/bar/{{bar.id}}/gereed" > yeet </a>
            </td>

        </tr>
        </tbody>
    {% endif%}
    {% endfor %}
    </table>
{% endblock %}
```
