## Introduction

AdminPage instance is needed to create page using the Settings API

## Example

    add_action( 'peasy_init', function() {
        $admin_page = PeasyAdmin\AdminPage( 'Test admin', 'test-admin' );
        $admin_page->setup();
    } );

## Reference

- `PeasyAdmin\AdminPage::__construct( $title, $slug )`: Constructor accepts admin page title and slug. It is recommended to write slug using dashes (-). Check the additional notes section for details

- `PeasyAdmin\AdminPage::section( $title ) : PeasyAdmin\Section`: Creates section with title and return the newly created section instance. 

- `PeasyAdmin\AdminPage::setup()`: Initializes the admin page by registering all the sections and fields using Settings API. This function should always be called after all the fields and sections are created.

## Additional Notes

Peasy Admin creates form names and database records by converting dashes (`-`) into underscores (`_`). Therefore, it is highly recommended to use dashes for the slug attribute. 