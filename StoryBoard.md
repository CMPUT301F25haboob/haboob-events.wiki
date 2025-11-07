# Welcome to our storyboard! 

We have decided to use the same UI fragments for the app regardless of entrant, organizer, or admin user status.
However, certain fragments will have extra buttons!
For example, an organizer has the ability to create new events, where an entrant does not. 

Here is the general flow of the app, starting with the login page:

| Login Page | Viewing Events |
|:-----------:|:-----------:|
| ![Bottom](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/entrant_1.png?raw=true) | ![Top](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/entrant_2.png?raw=true) |
_Note that clicking the settings gear brings you to the settings fragment_


Here's the general flow of creating an event:
| Creating Events | 
|:-----------:|
| ![Bottom](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/event_creation.png?raw=true) |

Here's the flow of using an admin settings:
| Accessing admin settings | 
|:-----------:|
| ![Bottom](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/screenshot-2025-10-21_16-35-26.png?raw=true) |

Here's our current progress:

Entrant Stuff:
<table>
  <thead>
    <tr>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Login Page</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Viewing Events (Main)</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Profile Details</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Event Details</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Joining Waitlist</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">QR Code (Through Share Button)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_login.png" 
          alt="Login Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/dev/Figma_pics/current_main_page.png" 
          alt="Viewing Events Main Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_profile.png" 
          alt="Event Details Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_event_page.png" 
          alt="Login Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_event%20waitlist.png" 
          alt="Viewing Events Main Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_qr%20code.png" 
          alt="Viewing Events Main Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
    </tr>
  </tbody>
</table>

Organizer Stuff:
<table>
  <thead>
    <tr>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Organizer Home Page</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Event Options (Upon Selecting Specific Event)</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Event List Info</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Creating Event</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_organizer_events_page.png" 
          alt="Login Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_organizer_event_options.png" 
          alt="Viewing Events Main Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_view_lists.png" 
          alt="Event Details Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_create_event.png" 
          alt="Event Details Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
    </tr>
  </tbody>
</table>

Admin Stuff:
<table>
  <thead>
    <tr>
      <th style="padding: 10px; text-align: center; font-weight: bold;">Admin Panel</th>
      <th style="padding: 10px; text-align: center; font-weight: bold;">View Posters</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_admin_panel.png" 
          alt="Login Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
      <td style="border: none; padding: 10px;">
        <img 
          src="https://github.com/CMPUT301F25haboob/haboob-events/blob/67aad7b62da49650506be26ea62e3e0b24e4df1e/Figma_pics/current_view_posters.png" 
          alt="Viewing Events Main Page" 
          style="width: 150px; height: 300px; object-fit: cover;" 
        />
      </td>
    </tr>
  </tbody>
</table>


Here is the general flow of the app with how the app is currently looking and how it is expected to look in the future

| Login Page | Viewing Events |
|:-----------:|:-----------:|
| ![Bottom](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/entrant_1.png?raw=true) | ![Top](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/entrant_2.png?raw=true) |
_Note that clicking the settings gear brings you to the settings fragment_


Here's the general flow of creating an event:
| Creating Events | 
|:-----------:|
| ![Bottom](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/event_creation.png?raw=true) |

Here's the flow of using an admin settings:
| Accessing admin settings | 
|:-----------:|
| ![Bottom](https://github.com/CMPUT301F25haboob/haboob-events/blob/main/Figma_pics/screenshot-2025-10-21_16-35-26.png?raw=true) |