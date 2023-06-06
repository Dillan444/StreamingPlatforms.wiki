# Glosario de terminos
Genmymodel: [Diagrama de clases: Streaming](https://app.genmymodel.com/api/projects/_RJtpYP9sEe2JlLbgf0QSMg/diagrams/_RJtpY_9sEe2JlLbgf0QSMg/svg)

### Class `Platoforma`
> * **Atributos**: `nombre, logo, descripcion`
> * **Relaciones**: Se relaciona con `Canal` y `Streamer` de uno a muchos, ambos tiene una relacion de compocision hacia `Plataforma`

### Class `Canal`
> * **Atributos**: `nombre, baner, nombreStreamer, descripcion`
> * **Relaciones**: Se relaciona con `Streamer` de uno a muchos de compocisión, de agregacion hacia `Plataforma` y agregación de `Stream` hacia `Canal`

### Class `Streamer`
> * **Atributos**: `nickname, descripcion, redesSociales`
> * **Relaciones**: Relación de composición hacia `Plataforma` y dos relaciones de agregación de `Canal` y `Stream` hacia `Streamer`

### Class `Stream`
> * **Atributos**: Esta clase no posee atributos propios
> * **Relaciones**: Es compuesta por la clase `Categoria`. `Stream` es un componente de `Canal` y es una agregación de la clase `Streamer`

### Class `Categoria`
> * **Atributos**: `nombre, descripcion, imagen`
> * **Relaciones**: Es un componente de clase `Stream`

### Class `AppStreaming`
> * **Atributos**: `nombre`
> * **Relaciones**: Se asocia con la clase `Plataforma` con el fin de almacenar los dados de cada una y poder mostrarla mediante sus metodos.