## How it works?

Peasy Admin utilizes Settings API and Options API to register and create the form and save, retrieve data from the database. As a result, this plugin also has the concepts of admin page, sections, and fields. 

## Usage

Due to Wordpress not having definitive order on how plugins are loaded, it is highly recommend to take advantage of `peasy_init` action. This actions is called dispatched the plugin is initialized; therefore, ensuring that all the API classes will be available for creating the admin page: 

    add_action( 'peasy_init', function() {
        $admin_page = new PeasyAdmin\AdminPage( 'My Admin Page', 'my-admin-page' );
        $admin_page->setup();
    } );

This example will create an empty Admin Page. `setup` method is responsible for translating PeasyAdmin API into Settings API.