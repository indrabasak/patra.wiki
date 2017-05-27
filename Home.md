[[img/logo-paleblue-candara_215px.png]]


Patra
======================
Patra is a visualizer of [Dropwizard Metrics](http://metrics.dropwizard.io/).

## Installation
Download all the HTML, JavaScript and CSS files from the `dist` directory and copy them to the `resources` folder of your java project.

Make modification to the URL specified in the `patra.init` method of `index.html`. By default, it points to: 

```javascript
patra.init('http://localhost:8080/metrics/metrics');
```
The URL points to the location where the `ServletRegistrationBean` is reporting the `Dropwizard` metrics. If you have copied the files to the `resources` folder of your java project, you can change the URL to:

```javascript
patra.init('metrics/metrics');
```

Once your application has started, you should be able to view the metrics by pointing to Patra's `index.html` on any web browser.

## Usage

[[img/patra-demo.gif]]

The default view of Patra is metrics browser (`Overview`). It displays metrics based on the node you select in the
metrics tree. Metrics are grouped based on Dropwizard metrics types: `counters`, `gauges`, `meters`, and `timers`.

A metric name is broken up into hierarchial tree nodes based on `.` (dot) delimter. For example, a metric named 
`timer.test.metric.a` and of type `timers` will show up under the `timers` metric node as:

[[img/ex-metric-naming.png]]

Only a tree node with icons [[img/blue-graph.png]] or [[img/green-graph.png]], will show the metric graph(s) on the right panel.
