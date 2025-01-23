# Date Picker

## Date Picker XML Structure

```ascii
DatePicker (.date-picker)
├── TextField (.date-picker-display-node)
│   ├── Text (.text)
├── StackPane (.arrow-button)
│   ├── Region (.arrow)
```

## Date Picker Popup XML Structure

```ascii
VBox (.date-picker-popup)
├── BorderPane (.month-year-pane)
│   ├── HBox (.spinner)
│   │   ├── Button (.left-button)
│   │   │   ├── StackPane (.left-arrow)
│   │   ├── Label (.spinner-label)
│   │   ├── Button (.right-button)
│   │   │   ├── StackPane (.right-arrow)
├── StackPane (.arrow-button)
│   ├── Region (.arrow)
```