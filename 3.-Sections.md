## Introduction

Sections in Peasy Admin operate the same way they function in Settings API. Sections are logical blocks that group  fields together. They do not alter anything in the database. Sections in PeasyAdmin are made to abstract away the bloated code the Settings API provides.

## Creating a section

Once you have created `PeasyAdmin\AdminPage` instance, a section can be created using `section` function:

    $section = $admin_page->section( 'Section Title' );

This function creates `PeasyAdmin\Section` instance and you will immediately see a section being added to the page.

## Example

    add_action( 'peasy_init', function() {
        $admin_page = new PeasyAdmin\AdminPage( 'Test admin', 'test-admin' );
        $section = $admin_page->section( 'Section #1' );
        $section->description( 'My description' );
        $section->callback( function( $description ) {
             echo '<p style="color: red;">' . esc_html( $description ) . '</p>';
        } );
    } );

## Reference

- `PeasyAdmin\Section::description( string $description )`: Set description for the section
- `PeasyAdmin\Section::callback( callback $callback )`: Change default rendering function for section. Example:

      $section->callback( function( $description ) {
          echo '<p>' . esc_html( $description ) . '</p>';
      } );

- `PeasyAdmin\Section::fields() : PeasyAdmin\FieldSet`: Accesses FieldSet member variable that is responsible for creating all the fields.
