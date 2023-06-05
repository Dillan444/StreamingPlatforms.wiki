# Glosario de terminos
Genmymodel: [Diagrama de clases: Streaming](https://app.genmymodel.com/api/projects/_RJtpYP9sEe2JlLbgf0QSMg/diagrams/_RJtpY_9sEe2JlLbgf0QSMg/svg)

### Class `Platoforma`
> * **Atributos**: `nombre, logo, descripcion`
> * **Relaciones**: Se relaciona con `Canal` y `Streamer` de uno a muchos, ambos tiene una relacion de compocision hacia `Plataforma`

### Class `Canal`
> * **Atributos**: `nombre, baner, nombreStreamer, descripcion`
> * **Relaciones**: Se relaciona con `Streamer` de uno a muchos de compocisión, de agregacion hacia `Plataforma` y agregación de `Stream` hacia `Canal`

