**The x windowing system**

- X defines no user interface, but provides the means to make one.
	- X Windowing system 
		-  1. Hardware level ---> X server
		-  2. Application level ---> X client
- Both communicate using X protocol.
- X Server --->  performs the low-level operation of drawing the graphics onscreen.
	-  X server talks directly to the graphics card
	- must use an X server specific to your graphics card, and it must be configured with appropriate resolution, refresh rate, color depth, and so on.
	- configuration file is named xorg.conf
	- X server listens for user input via the mouse and keyboard and relays keyboard presses and mouse clicks to X client applications.
	- These messages are called events.
- X Client ---> X client is any program that uses the X Window System as a GUI. 
	- X client wait for user events sent by the X server and responds by sending redraw messages back to the server. 
	- X client doesn't need to be on the same machine as the X server.
- X Protocol ---> X client and X server communicate using the X Protocol.
	- enables the client and server to be separated over a network.
- Xlib ---> library used indirectly by an X client to generate the X Protocol messages.
	- very low - level API to allow the client to draw very basic elements on the X server and to respond to input.
	- Xlib is very low level .
	- you need to write 100's of lines of code to create a simplest of menu.


# **GTK+**

- built on top of a number of other libraries -->
	- GObject — implements an object-oriented system in C without requiring C++.
	- GLib — provides low-level data structures, types, thread support, the event loop,                    and dynamic loading.
	- Pango — supports text rendering and layout.
	- GDK, the GIMP Drawing Kit — handles low-level graphics rendering on top of the                                                          Xlib
	- GdkPixbuf — helps manipulate images within GTK+ programs.
	- Xlib — provides the low-level graphics on Linux and UNIX systems.
	- ATK — helps you create accessible applications and allows users to run your                           applications with screen readers and other accessibility tools.


# **Glib Type system**
- C data types inside glib --->
	- gint, guint, gchar, guchar, glong, gulong, gfloat, and gdouble.
	- gpointer --> void pointer.
	- gboolean --> represent boolean values.-->integer data type.
	- gint8, guint8, gint16, guint16, gint32, and guint32

# **GTK+ Object System**
- GObject
	+----GInitiallyUnowned
	+----GtkObject
			+----GtkWidget
					+----GtkContainer
							+----GtkBin
									+----GtkWindow

- GtkWindow is a child of GtkBin.--> similarly understand.
- GtkWindow inherits from GtkContainer, which inherits from GtkWidget.
- all widget creation functions return a GtkWidget type.


# **Creating a plain gtk window**

```
#include <gtk/gtk.h>

int main(int argc, char *argv[])
{
	gtk_init(&argc,&argv);
	GtkWidget *win = gtk_window_new(GTK_WINDOW_TOPLEVEL);
	gtk_widget_show(win);
	gtk_main();
	return 0;
}
```

`gtk_init(&argc,&argv)` ---> at every start of the any application.

 initialises all the internal variables used by the GTK library and sets it up ready
to use. 

`GtkWidget *win = gtk_window_new (GTK_WINDOW_TOPLEVEL);` ---> 

creates a widget of type GtkWindow
creates a window in a hidden state.
GTK_WINDOW_TOPLEVEL: A standard framed window.
GTK_WINDOW_POPUP: A frameless window suitable for dialog boxes

`gtk_widget_show (win);`  ---> 

 tells GTK to show the widget we have just created.
 takes the gtk widget pointer as a parameter.

`gtk_main ();` ---> 

runs the main loop of gtk.
starts up the interactivity process by passing control to GTK+ and doesn’t return until a call to gtk_main_quit is made.

# **GTK Containers**

`gtk_container_add(GtkContainer *container , GtkWidget *widget);`

this function places a GtkWidget inside a GtkContainer and takes the container and widget as arguments.

to convert a GtkWindow object to the GtkContainer type use the macro
GTK_CONTAINER(widget) to convert it.

GtkWindow is child of GtkContainer therefore it inherits the properties of GtkContainer therefore it is possible to cast GtkWindow object into GtkContainer type.


# **GTK+ events signals and callbacks**

- GTK+ has its own system of events and event listeners, known as signals and callbacks.
- gtk uses pointer to a function, to set the signal handler.
- GTK+ signal is emitted by a GtkObject when something such as user input occurs.
- function that is connected to a signal is called whenever that signal is emitted, is known as a callback function.
- callback function prototype --->
	`void a_callback_function ( GtkWidget *widget, gpointer user_data);`
- **Callback function** --> two parameters---> 1. pointer to the widget that emitted singnal.
										2. any arbitrary pointer you want to use for your purpose.
- Connecting the callback function --->
	- `gulong g_signal_connect(gpointer *widget , const gchar *signal_name , GCallback func , gpointer user_data );`
		- `gpointer *widget` ---> the widget on which the action will be performed. The pointer of this widget is given to the callback function as parameter/argument.
		- `const gchar *signal_name` ---> signal name as a string --> there are list of signal strings for different purposes.
		- `GCallback func` ---> a callback function pointer. --> this function has two parameter 1. of GtkWidget type pointer , 2. of arbitrary data given by user.
		- `gpointer user_data` ---> you arbitrary pointer. --> this is bassed a the user_data to the callback function.
		- [[g_signal_connect.canvas|g_signal_connect]]

# **Packing Box Widgets**---> GtkBox ---> class

- **Creating Packing Boxes**
	- Main Class --> GtkBox
		- SubClasses ---> 1. GtkHBox ---> single Horizontal Row Packing Box Widget
				`GtkWidget* gtk_hbox_new (gboolean homogeneous, gint spacing);`
						 2. GtkVBox ---> sigle Verticle Row Packing Box Widget
				`GtkWidget* gtk_vbox_new (gboolean homogeneous, gint spacing);`

	- homogenous -> value --> TRUE,FALSE. ---> forces contained widgets to occupy equal space.
	- spacing ---> gap between widgets in pixels.

- **Adding Widgets in Boxes**
	- gtk_box_pack_start
	`void gtk_box_pack_start (GtkBox *box, GtkWidget *child,gbooleanexpand,                                                 gboolean fill, guint padding);`
	- gtk_box_pack_end
	`void gtk_box_pack_end (GtkBox *box, GtkWidget *child, gboolean expand,                                                 gboolean fill, guint padding);`
	- `GtkBox *box`--->box to be filled.
	- `GtkWidget *child`---> widget to be placed inside the box.
	- `gboolean expand`-->True/False.
	- `gboolean fill`-->True/False.
	- `guint padding`--> padding size in pixels around widget.



# GtkWindow

```
- GtkWidget* gtk_window_new (GtkWindowType type);
- void gtk_window_set_title (GtkWindow *window, const gchar *title);
- void gtk_window_set_position (GtkWindow *window, GtkWindowPosition position);
- void gtk_window_set_default_size (GtkWindow *window, gint width, gint height);
- void gtk_window_resize (GtkWindow *window, gint width, gint height);
- void gtk_window_set_resizable (GtkWindow *window, gboolean resizable);
- void gtk_window_present (GtkWindow *window);
- void gtk_window_maximize (GtkWindow *window);
- void gtk_window_unmaximize (GtkWindow *window);

```

# GtkEntry

```
- GtkWidget* gtk_entry_new (void);
- GtkWidget* gtk_entry_new_with_max_length (gint max);
- void gtk_entry_set_max_length (GtkEntry *entry, gint max);
- G_CONST_RETURN gchar* gtk_entry_get_text (GtkEntry *entry);
- void gtk_entry_set_text (GtkEntry *entry, const gchar *text);
- void gtk_entry_append_text (GtkEntry *entry, const gchar *text);
- void gtk_entry_prepend_text (GtkEntry *entry, const gchar *text);
- void gtk_entry_set_visibility (GtkEntry *entry, gboolean visible);
- void gtk_entry_set_invisible_char (GtkEntry *entry, gchar invch);
- void gtk_entry_set_editable (GtkEntry *entry, gboolean editable);

```

# GtkSpinButton

GtkWidget
	+----GtkEntry
			+----GtkSpinButton

```

- GtkWidget* gtk_spin_button_new (GtkAdjustment *adjustment, gdouble climb_rate, guint digits);

--> adjustment ---> adjustment object
--> climb_rate ---> rate of acceleration when up or down button is hold down
--> digits ---> number of decimal places to display

- GtkWidget* gtk_spin_button_new_with_range (gdouble min, gdouble max, gdouble                                                                             step);
- void gtk_spin_button_set_digits (GtkSpinButton *spin_button, guint digits);
- void gtk_spin_button_set_increments (GtkSpinButton *spin_button, gdouble step,                                                                    gdouble page);
- void gtk_spin_button_set_range (GtkSpinButton *spin_button, gdouble min,                                                                     gdouble max);
- gdouble gtk_spin_button_get_value (GtkSpinButton *spin_button);
- gint gtk_spin_button_get_value_as_int (GtkSpinButton *spin_button);
- void gtk_spin_button_set_value (GtkSpinButton *spin_button, gdouble value);

```

**GtkAdjustment** ---> Object containing logic to deal with bounded values.
			 ---> Used with many GTK+ widgets other than SpinButton.
````
GtkAdjustment*
gtk_adjustment_new (
  gdouble value,
  gdouble lower,
  gdouble upper,
  gdouble step_increment,
  gdouble page_increment,
  gdouble page_size
)

value ---> initial value
lower ---> minimum value
upper ---> maximum value
step_increment ---> minimum increment of decrement

````

# GtkButton

GtkButton
	+----GtkToggleButton
			+----GtkCheckButton
					+----GtkRadioButton

**GtkToggleButton** ---> similar to normal button but posseses state --> On/Off 
					User clicks toggle button --> emits a "clicked" signal in user manner

```
- GtkWidget* gtk_toggle_button_new (void);
- GtkWidget* gtk_toggle_button_new_with_label (const gchar *label);
- gboolean gtk_toggle_button_get_active (GtkToggleButton *toggle_button);
- void gtk_toggle_button_set_active (GtkToggleButton *toggle_button,
- gboolean is_active);

```

**GtkCheckButton** --->

```
GtkWidget* gtk_check_button_new (void);
GtkWidget* gtk_check_button_new_with_label (const gchar *label);

```

**GtkRadioButton** --->

```
GtkWidget* gtk_radio_button_new (GSList *group);
GtkWidget* gtk_radio_button_new_from_widget (GtkRadioButton *group);
GtkWidget* gtk_radio_button_new_with_label (GSList *group, const gchar *label);
void gtk_radio_button_set_group (GtkRadioButton *radio_button, GSList *group);
GSList* gtk_radio_button_get_group (GtkRadioButton *radio_button);

```

# GtkTreeView

GtkWidget
	+----GtkContainer
			+----GtkTreeView

-  views of data, mix text, and bitmap graphics, and even input data using GtkEntry widgets etc.
- [[GtkTreeView.canvas|GtkTreeView]]
- MVC (model-view-controller) design
	- GtkTreeView ===> View
	- GtkTreeViewColumn ===> View
	- GtkCellRenderer ===> View
	- GtkTreeModel ===> Model
```
GtkTreeStore*
gtk_tree_store_new (
  gint n_columns,
  G_TYPE_STRING,
  G_TYPE_BOOLEAN,
  G_TYPE_INT,
  ....however much you want to add
)

gint n_columns ---> No. of Columns
and rest is the array of GType of each column --> what kind of gtk image, text, checkbox etc we want inside the column.

```

```
void
gtk_tree_store_append (
  GtkTreeStore* tree_store,
  GtkTreeIter* iter,
  GtkTreeIter* parent
)

iter --> child row.
parent --> parent row 

if it's the first row and initial with no child put parent as NULL

```

```
void
gtk_tree_store_set (
  GtkTreeStore* tree_store,
  GtkTreeIter* iter,
  pair_of_column_no_and_it_it's_value...
)

iter --> parent or the child row
rest is the the pair of column no. and it's value.

e.g. gtk_tree_store_set(store, parent_iter, 0, "zero", 1, "1", -1);
	here two items are added in the 0th and 1st column inthe parent_iter row.
	-1 declares that it is the end of the parent_iter row entries.

```

```
GtkWidget*
gtk_tree_view_new_with_model (
  GtkTreeModel* model
)

model is of two type :- GtkTreeStore and GtkListStore
you can use this directly or can also use :-

GtkWidget*
gtk_tree_view_new (
  void
)

with :-

void
gtk_tree_view_set_model (
  GtkTreeView* tree_view,
  GtkTreeModel* model
)

//yahi main widget bana raha hai jo ki kisi container window me add hoga.

```


# Used_till_now

- gtk_window_new()
- gtk_window_set_title()
- gtk_window_set_position()
- gtk_window_set_default_size()
- gtk_window_set_resizable()
- gtk_entry_new()
- gtk_entry_get_text()
- gtk_entry_set_visibility()
- gtk_main()
- gtk_main_quit()
- gtk_init()
- gtk_label_new()
- gtk_button_new()
- gtk_button_new_with_label()
- g_signal_connect()
- gtk_widget_show_all()
- gtk_hbox_new()
- gtk_vbox_new()
- gtk_box_pack_start()
- gtk_box_pack_end()
- gtk_container_add()
- gtk_adjustment_new()
- gtk_spin_button_new()
- gtk_toggle_button_new_with_label()
- gtk_toggle_button_get_active()
- gtk_check_button_new()
- gtk_radio_button_new()
- gtk_radio_button_new_from_widget()
- gtk_tree_store_new()
- gtk_tree_store_append()
- gtk_tree_store_set()


# Macros_used_till_now

**Explicit Object Conversion Macro**
- GTK_CONTAINER
- GTK_WINDOW
- GTK_ADJUSTMENT
- GTK_BOX
- GTK_ENTRY
- GTK_TOGGLE_BUTTON
- 


**Other macros**
- G_CALLBACK
- GTK_WINDOW_TOPLEVEL
- GTK_WIN_POS_CENTER

# Left to understand
- GTK Classes
	- GTK Ancestors
	- GTK constructor
	- GTK Instance Method
	- GTK functions
	- GTK signals
	- GTK Virtual Method
- GTK Interface
	- GTK methods
	- GTK properties
	- GTK virtual methods
	- GTK signals
- GTK Struct
	- GTK constructors
	- GTK function
	- GTK method
- GTK Aliases
	- only description
- GTK Enum
	- GTK members
- GTK Bitfields
	- GTK members
- GTK Error Domain
	- GTK member
	- GTK function
- GTK Callbacks
- GTK Macros
- GTK Constants

