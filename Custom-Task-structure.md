To reduce the number of tasks required to run, this analysis implements a modified task structure from the [default structure](https://github.com/uhh-cms/columnflow/issues/25) defined in Columnflow. The reduced structure looks something like this:

### Graph (only relevant tasks)

```mermaid
graph TD
    classDef WF stroke: #83b, stroke-width: 3px
    classDef TODO fill: #f17925
    classDef DEC fill: #0aacfc

    GetDatasetLFNs(GetDatasetLFNs)
    DirectReduceEvents(CustomReduceEvents)
    MergeSelectionStats(MergeSelectionStats)
    MergeReductionStats(MergeReductionStats)
    MergeReducedEvents(MergedReducedEvents)
    ProduceColumns(ProduceColumns)
    CreateHistograms(CreateHistograms)
    MergeHistograms(MergeHistograms)
    CreateYieldTable(CreateYieldTable)
    PlotVariables1D(PlotVariables1D)
    PlotVariables2D(PlotVariables2D)
    PlotVariablesPerProcess2D(PlotVariablesPerProcess2D)

    class CalibrateEvents WF
    class SelectEvents WF
    class DirectReduceEvents WF
    class MergeReducedEvents WF
    class MergeSelectionStats TODO
    class ProduceColumns WF
    class CreateHistograms WF
    class MergeHistograms WF
    class PlotVariables1D WF
    class PlotVariables2D WF
    class PlotVariablesPerProcess2D WF

    %% top part
    GetDatasetLFNs --lfns--> DirectReduceEvents

    %% merging 1 left
    DirectReduceEvents ==stats==> MergeSelectionStats

    %% merging 1 right
    DirectReduceEvents ==sizes==> MergeReductionStats
    MergeReductionStats --factors--> MergeReducedEvents
    DirectReduceEvents ==events==> MergeReducedEvents

    %% additional columns
    MergeReducedEvents --events--> CreateHistograms
    MergeReducedEvents --events--> ProduceColumns
    ProduceColumns -.cols.-> CreateHistograms
    
    %% merging 2
    CreateHistograms ==hists==> MergeHistograms

    %% tables
    MergeHistograms --hists--> CreateYieldTable

    %% plots
    MergeHistograms --hists--> PlotVariables2D
    PlotVariables2D -.wrapper.-> PlotVariablesPerProcess2D
    MergeHistograms --hists--> PlotVariables1D

    subgraph Merging 1
        MergeReductionStats
        MergeReducedEvents
    end

    subgraph Merging 2
        MergeHistograms
    end


    subgraph Tables
        CreateYieldTable
    end

    subgraph Plots
        PlotVariables2D
        PlotVariablesPerProcess2D
        PlotVariables1D
    end
```
