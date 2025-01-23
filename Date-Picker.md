## Date Picker XML Structure

<div style="display: flex;">
  <div style="flex: 1; overflow-y: auto;">

    DatePicker      (.date-picker)
    ├── TextField       (.date-picker-display-node)
    │   ├── Text            (.text)
    ├── StackPane       (.arrow-button)
    │   ├── Region          (.arrow)

  </div>
  <div style="flex: 1; overflow-y: auto; display: flex; justify-content: center; align-items: center;">
    <img src="img/date-picker/date-picker.png" style="border-radius: 5px;">
  </div>
</div>



## Date Picker Popup XML Structure

<div style="display: flex;">
  <div style="flex: 1; overflow-y: auto;">

    VBox                (.date-picker-popup)
    ├── BorderPane          (.month-year-pane)
    │   ├── HBox                (.spinner)
    │   │   ├── Button              (.left-button)
    │   │   │   ├── StackPane           (.left-arrow)
    │   │   ├── Label               (.spinner-label)
    │   │   ├── Button              (.right-button)
    │   │   │   ├── StackPane           (.right-arrow)
    ├── GridPane         (.calendar-grid)
    │   ├── Cell            (.day-name-cell)
    │   ├── Cell            (.week-number-cell)
    │   ├── DateCell        (.day-cell) -> {.today .selected}
    │   ├── DateCell        (.day-cell .previous-month)
    │   ├── DateCell        (.day-cell .next-month)

  </div>
  <div style="flex: 1; overflow-y: auto; display: flex; justify-content: center; align-items: center;">
    <img src="img/date-picker/date-picker-popup.png" style="border-radius: 5px;">
  </div>
</div>