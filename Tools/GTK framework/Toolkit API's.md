# GtkWindow

- [x] GtkWidget* gtk_window_new (GtkWindowType type);
- [x] void gtk_window_set_title (GtkWindow *window, const gchar *title);
- [x] void gtk_window_set_position (GtkWindow *window, GtkWindowPosition position);
- [x] void gtk_window_set_default_size (GtkWindow *window, gint width, gint height);
- [ ] void gtk_window_resize (GtkWindow *window, gint width, gint height);
- [ ] void gtk_window_set_resizable (GtkWindow *window, gboolean resizable);
- [ ] void gtk_window_present (GtkWindow *window);
- [ ] void gtk_window_maximize (GtkWindow *window);
- [ ] void gtk_window_unmaximize (GtkWindow *window);


# GtkEntry

- [x] GtkWidget* gtk_entry_new (void);
- [ ] GtkWidget* gtk_entry_new_with_max_length (gint max);
- [ ] void gtk_entry_set_max_length (GtkEntry *entry, gint max);
- [x] G_CONST_RETURN gchar* gtk_entry_get_text (GtkEntry *entry);
- [ ] void gtk_entry_set_text (GtkEntry *entry, const gchar *text);
- [ ] void gtk_entry_append_text (GtkEntry *entry, const gchar *text);
- [ ] void gtk_entry_prepend_text (GtkEntry *entry, const gchar *text);
- [x] void gtk_entry_set_visibility (GtkEntry *entry, gboolean visible);
- [ ] void gtk_entry_set_invisible_char (GtkEntry *entry, gchar invch);
- [ ] void gtk_entry_set_editable (GtkEntry *entry, gboolean editable);

# GtkSpinButton

- [ ] GtkWidget* gtk_spin_button_new (GtkAdjustment *adjustment, gdouble climb_rate, guint digits);
- [ ] GtkWidget* gtk_spin_button_new_with_range (gdouble min, gdouble max, gdouble step);
- [ ] void gtk_spin_button_set_digits (GtkSpinButton *spin_button, guint digits);
- [ ] void gtk_spin_button_set_increments (GtkSpinButton *spin_button, gdouble step,
- [ ] gdouble page);
- [ ] void gtk_spin_button_set_range (GtkSpinButton *spin_button, gdouble min,
- [ ] gdouble max);
- [ ] gdouble gtk_spin_button_get_value (GtkSpinButton *spin_button);
- [ ] gint gtk_spin_button_get_value_as_int (GtkSpinButton *spin_button);
- [ ] void gtk_spin_button_set_value (GtkSpinButton *spin_button, gdouble value);

# GtkButton

**GtkToggleButton**
- [ ] GtkWidget* gtk_toggle_button_new (void);
- [ ] GtkWidget* gtk_toggle_button_new_with_label (const gchar *label);
- [x] gboolean gtk_toggle_button_get_active (GtkToggleButton *toggle_button);
- [ ] void gtk_toggle_button_set_active (GtkToggleButton *toggle_button,
- [ ] gboolean is_active);


# GtkTreeView

# GtkBoxes



# GtkContainer


