bestelling controller
```

 /**
     * @Route("/bon/{id}", name="bonshow")
     */
    public function bon($id)
    {
        $bons = $this->getDoctrine()->getRepository(Bestelling::class)->findBy(['bon'=> $id]);
        $totaal = 0;
        foreach ($bons as $bon)
        {
            var_dump($bon->getmenuitem()->getprijs());
            $totaal += $bon->getmenuitem()->getprijs();

        }

        return $this->render('bestelling/bon.html.twig', [
            'bons' => $bons,
            'totaal' => $totaal
        ]);

    }
```

twig
```

{% extends 'base.html.twig' %}

{% block title %}Bestelling index{% endblock %}

{% block body %}
    <h1>Bestelling index</h1>

    <table class="table">
        <thead>
            <tr>
                <th>Id</th>
                <th>menuitem</th>
                <th>bon</th>
                <th>Prijs</th>
                <th> totaal prijs </th>
                <th>reservering</th>
                <th>afgehandeltt</th>
                <th>actions</th>
                <th>bon</th>
            </tr>
        </thead>
        <tbody>
        {% for bestelling in bestellings %}
            <tr>
                <td>{{ bestelling.id }}</td>
                <td>{{ bestelling.menuitem }}</td>
                <td>{{ bestelling.bon }}</td>
                <td>{{ bestelling.menuitem.prijs }}</td>
                <td>            </td>
                <td>{{ bestelling.reservering }}</td>
                <td>{{ bestelling.afgehandelt }}</td>
                <td>
                    <a href="{{ path('bestelling_show', {'id': bestelling.id}) }}">show</a>
                    <a href="{{ path('bestelling_edit', {'id': bestelling.id}) }}">edit</a>
                </td>
                <td><a href="bon/{{ bestelling.bon.id }}">bon</a> </td>
                <td><a href="pdf/{{ bestelling.bon.id }}">bon</a> </td>


            </tr>
        {% else %}
            <tr>
                <td colspan="2">no records found</td>
            </tr>
        {% endfor %}
        </tbody>
    </table>

    <a href="{{ path('bestelling_new') }}">Create new</a>
{% endblock %}
```
