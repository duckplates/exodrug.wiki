Maak een boalean in de bestelling entity
```

afgehandelt
```

Doe dit in de barcontroller boven de drankjes/hapjes ophaler
```

    /**
     * @Route("/bar/{id}/gereed", name="barapprove")
     */
    public function aprove($id)
    {
        $em = $this->getDoctrine()->getManager();
        $gereeddrank = $this->getDoctrine()->getRepository(Bestelling::class)->find($id);
        $gereeddrank->setAfgehandelt(true);
        $em->persist($gereeddrank);
        $em->flush();

        return $this->redirect('/bestelling');
    }
```

twig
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
