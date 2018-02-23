<ui-select ng-model="model.people">
        <ui-select-match>{{$select.selected.name}}</ui-select-match>
        <ui-select-choices ui-disable-choice="value.status == 'inactive'" repeat="value.id as value in options | filter: $select.search">
            <div ng-bind-html="value.name | highlight: $select.search"></div>
        </ui-select-choices>
    </ui-select>

SimMobility is an integrated simulation platform for analyzing future mobility scenarios. This wiki contains the information about the models and the software developed for the simulator. <br>

* [Overview of SimMobility](https://github.com/smart-fm/simmobility-prod/wiki/Introduction-to-SimMobility)  

* [Installation instructions](https://github.com/smart-fm/simmobility-prod/wiki/SimMobility-Installation-Instruction)  

* [Inputs and Outputs](https://github.com/smart-fm/simmobility-prod/wiki/input_output)  

* [Running SimMobility](https://github.com/smart-fm/simmobility-prod/wiki/Running-SimMobility)  

* [Software Architecture](https://github.com/smart-fm/simmobility-prod/wiki/SimMobility-Software-Architecture)

* Modeling Manual
    - [Short-term](https://github.com/smart-fm/simmobility-prod/wiki/Short-Term-Framework)
    - [Mid-term](https://github.com/smart-fm/simmobility-prod/wiki/Mid-Term-Framework)
    - Long-term
    - Integration

* [Case Studies](https://github.com/smart-fm/simmobility-prod/wiki/Case-Studies) 

* [Simulation Output Visualisation](https://github.com/smart-fm/simmobility-prod/wiki/Simulation-output-visualization)