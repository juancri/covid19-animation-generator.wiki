## ¿Cuáles son las fuentes?

Los gráficos son generados utilizando datos de estos repositorios:

- MINSAL:
  - [Datos-COVID19: repo del Ministerio de Ciencia](https://github.com/MinCiencia/Datos-COVID19)
  - [covid19-vaccination: repo de JC Olivares](https://github.com/juancri/covid19-vaccination)
- [Repositorio de John Hopkins University - Center for Systems Science and Engineering](https://github.com/CSSEGISandData/COVID-19). 

### Fuentes antiguas

- ~~MINSAL: [repo de Jorge Pérez](https://github.com/jorgeperezrojas/covid19-data)~~
- ~~Encuesta SOCHIMI: [planilla Jorge Pérez](https://docs.google.com/spreadsheets/d/1mLx2L8nMaRZu0Sy4lyFniDewl6jDcgnxB_d0lHG-boc/edit#gid=267863881)~~
- ~~Cuarentenas: [Planilla de Domingo Moreno](https://docs.google.com/spreadsheets/d/1IjirW9zoW5H-x8AnQcQaKXZXiS1tCuTs0PxSkNxYE0g/edit#gid=0)~~


## ¿Cómo se interpreta cada gráfico?

Al final del título de cada gráfico publicado desde el 01/06/2020 puedes encontrar el código del gráfico correspondiente. Puedes usar ese código para buscar la explicación en la página [Gráficos](./Gr%C3%A1ficos).

## Lo importante es la letalidad

- Puede ser a largo plazo. La letalidad baja habla bien del sistema de salud pero, a medida que su capacidad es sobrepasada, la letalidad se dispara. 
- Hay algunos cuestionamientos a la forma en que Chile ha atribuido la causal de COVID-19 a cada muerte.
- Desde el 5 de junio, se publica [esta animación de la letalidad en Sudamérica](https://github.com/juancri/covid19-animation-generator/wiki/Gr%C3%A1ficos#tasa-de-mortalidad-sudam%C3%A9rica-graficocovid018)
- También se publica [esta animación de mortalidad (muertes / millón de habitantes)](https://github.com/juancri/covid19-animation-generator/wiki/Gr%C3%A1ficos#muertes-por-mill%C3%B3n-de-habitantes-sudam%C3%A9rica-graficocovid020)

## ¿Por qué ya no se publica el gráfico de positividad en la Región Metropolitana?

La información publicada por el MINSAL a nivel regional corresponde a la cantidad de PCRs procesados en los laboratorios de cada región y no necesariamente corresponden a la misma cantidad de pacientes. Durante algún tiempo, cuando la Región Metropolitana representaba la mayor cantidad de casos, se utilizó la positividad de los laboratorios de la región, sin embargo, al estar actualmente procesándose muestras de otras regiones, no es posible realizar este cálculo.

## ¿Por qué en algunos gráficos la curva de Chile tiene saltos o tiene una línea punteada?

Esto se debe al [cambio metodológico para el cálculo de muertes vinculadas a COVID-19](https://www.biobiochile.cl/noticias/nacional/chile/2020/06/08/guia-definitiva-evitar-contagiarte-covid-19.shtml). La línea punteada o los saltos permiten identificar el cambio de estrategia (entre el 06/06/2020 y el 08/06/2020, dependiendo del gráfico).

En otros gráficos, también se utiliza la línea punteada para demarcar momentos en el que los datos no estuvieron disponibles. Por ejemplo, puedes ver [este gráfico de tasa de tests PCR positivos en la Región Metropolitana](https://github.com/juancri/covid19-animation-generator/wiki/Gr%C3%A1ficos#tasa-de-positivos-tests-pcr-regi%C3%B3n-metropolitana-chile-graficocovid022).

## ¿Por qué no está Ecuador todos los gráficos de Sudamérica? ¿Por qué Ecuador tiene cambios tan bruscos?

Ecuador ha tenido algunos problemas en sus datos. Hay más información técnica [aquí](https://github.com/CSSEGISandData/COVID-19/issues/2502). Fue quitado durante algunas semanas, pero aparece nuevamente en los gráficos generados desde el Sábado 30/05/2020.

## ¿Por qué algunos gráficos no tienen fecha?

Esto permite ver el estado de cada serie (país, región, etc) según la cantidad de contagiados totales, en vez de la fecha (que en realidad es un dato irrelevante para el contagio del virus). Hay una explicación más detallada en [este video de minutephysics](https://www.youtube.com/watch?v=54XLXg4fYsc). Más información en [Gráficos](./Gr%C3%A1ficos).

## ¿Cómo se interpretan los gráficos que no tienen fecha?

Cuando el crecimiento es exponencial, las curvas (líneas) tenderán a irse hacia la identidad (diagonal). Cuando se controla el crecimiento, la curva (línea) tenderá a ir hacia abajo. Puedes ver, por ejemplo, lo que sucede a España e Italia en [esta animación](https://twitter.com/covid19statsvid/status/1264410163844222976).

## En las gráficas de cuarentenas, ¿qué significan los colores?

- Verde: Sin cuarentena
- Amarillo: Cuarentena parcial
- Rojo: Cuarentena total

## ¿Qué significa el sufijo K?

[Mil](https://es.wikipedia.org/wiki/Prefijos_del_Sistema_Internacional)

## ¿Tienes un gráfico de pacientes recuperados?

No. Lamentablemente, esa métrica no es muy confiable ya que en Chile no se realiza un examen de salida para determinar que un paciente está recuperado.

## ¿En qué redes sociales están los videos?

Puedes verlos en:

- [Twitter](https://twitter.com/covid19statsvid)
- [Instagram](https://www.instagram.com/covid19statsvideos/)
- [Facebook](https://www.facebook.com/covid19statsvideos/)

## ¿Cómo bajo un video?

Con [youtube-dl](https://ytdl-org.github.io/youtube-dl/index.html) o usando [Video Downloader Bot](https://twitter.com/DownloaderBot).

## ¿Puedo usar tu video para X, Y o Z?

Sí. Si eres de un medio, mira las siguientes pregunta.

## Soy de un medio, ¿podemos usar uno de los videos existentes?

Sí. Puedes darme crédito citando la cuenta de [Twitter](https://twitter.com/covid19statsvid) o [Instagram](https://www.instagram.com/covid19statsvideos/). Si me puedes avisar por Twitter, te lo agradecería.

## Soy de un medio, ¿podemos conseguir videos en alta calidad y con ciertos parámetros específicos?

Sí. Puedes [enviarme un DM](https://twitter.com/covid19statsvid).

## ¿Puedes hacer un gráfico de X, Y o Z?

Puedes dejar tu sugerencia [aquí](https://forms.gle/1dBb1crrJPqxjNha7). **Por favor**, asegúrate de que la animación que estás pidiendo no existe aún.

## ¿Por qué las animaciones de comunas no se publican todos los días?

~~Estas animaciones están basadas en los datos del reporte epidemiológico publicado por el MINSAL dos veces por semana. Generalmente, publico gráficos de comunas durante las 24 horas siguientes a la publicación del informe.~~ Ya no publicamos videos todos los días. Estamos intentando publicar gráficos una vez por semana, pero dependemos de las fuentes de datos que han cambiado durante los últimos meses.

## ¿Con qué software haces las gráficas?

Con [este](https://github.com/juancri/covid19-animation-generator).

## ¿Por qué no se hace esto o aquello (ALGUNA POLÍTICA PÚBLICA)?

Cualquier sugerencia de este tipo debe ser dirigida al [MINSAL](https://twitter.com/ministeriosalud).

## ¿Por qué publicas sólo gráficas que dejan mal a Chile?

He estado publicando graficas desde finales de febrero y solo reflejan la realidad chilena. Cualquier sugerencia sobre políticas públicas que pueden afectar las gráficas debe ser dirigida al [MINSAL](https://twitter.com/ministeriosalud).

## El gráfico está malo/adulterado

Si crees que hay un error, puedes reportarlo [aquí](https://github.com/juancri/covid19-animation-generator/issues).