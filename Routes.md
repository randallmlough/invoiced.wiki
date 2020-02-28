# Routes

## API Routes

Api base url: `/api/v1`
<br>
Example: a `post` request to `/api/v1/auth/register` will register a new user
<details>
    <summary>/auth</summary>
    Manages user registration and authentication
    <ul>
        <details>
            <summary>`POST` /register</summary>
            Sending a `post` request to `/auth/register` will return a newly created user on success. On success cookies will be returned for session management authentication.
            <ul>
                <li>Method: POST</li>
                <li>Authentication required: <strong>FALSE</strong></li>
                <li>Required body params:
                    <ul>
                        <li>`name`</li>
                        <li>`email`</li>
                        <li>`password`</li>
                    </ul>
                </li>
                <li>Response status codes:
                    <ul>
                        <li>201 created</li>
                        <li>400 bad request</li>
                        <li>409 conflict (email or similar already exists)</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`POST` /authenticate</summary>
            Sending a `post` request to `/auth/authenticate` will return a newly created user on success. On success cookies will be returned for session management authentication.
            <ul>
                <li>Method: POST</li>
                <li>Authentication required: <strong>FALSE</strong></li>
                <li>Required body params:
                    <ul>
                        <li>`email`</li>
                        <li>`password`</li>
                    </ul>
                </li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/users</summary>
    Manages an the actins for the users resource
    <ul>
        <details>
            <summary>`GET` /</summary>
            Get all users. Will return a list of users public information. Ie. Their name and organization they are associated with.
            <ul>
                <li>Method: GET</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:id</summary>
            Get a user by its ID. Only the user can retrieve itself.
            <ul>
                <li>Method: GET</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`PUT` /:id</summary>
            Update a user by its ID. Only the user can update itself.
            <ul>
                <li>Methods: PUT</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /:id</summary>
            Delete a user by its ID. Only the user can delete itself.
            <ul>
                <li>Methods: DELETE</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/organizations</summary>
    Manages an the actins for the organizations resource
    <ul>
        <details>
            <summary>`GET` /</summary>
            Get all organizations
            <ul>
                <li>Method: GET</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`POST` /</summary>
            Create a new organization
            <ul>
                <li>Method: POST</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Body params:
                    <ul>
                        <li>`owner_id` <strong>required</strong> (the user ID who owns or will be the admin of this organization)</li>
                        <li>`name` <strong>required</strong> (the name of the organization)</li>
                        <li>`email` <strong>required</strong> (the email associated with this organization. <strong>must be unique</strong>)</li>
                    </ul>
                </li>
                <li>Response status codes:
                    <ul>
                        <li>201 created</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>/:id</summary>
            Routes and actions for a specific organization
            <ul>
            <details>
                <summary>`GET` /</summary>
                Get a an organization by its ID. Only users associated with the organization can view.
                <ul>
                    <li>Method: GET</li>
                    <li>Authentication required: <strong>TRUE</strong></li>
                    <li>Response status codes:
                        <ul>
                            <li>200 ok</li>
                            <li>400 bad request</li>
                            <li>401 unauthorized</li>
                            <li>404 not found</li>
                            <li>500 internal server error</li>
                        </ul>
                    </li>
                </ul>
            </details>
            <details>
                <summary>`PUT` /:id</summary>
                Update an organization by its ID. Only users associated with the organization and with proper permissions can update an organization.
                <ul>
                    <li>Methods: PUT</li>
                    <li>Authentication required: <strong>TRUE</strong></li>
                    <li>Response status codes:
                        <ul>
                            <li>200 ok</li>
                            <li>400 bad request</li>
                            <li>401 unauthorized</li>
                            <li>403 forbidden</li>
                            <li>404 not found</li>
                            <li>500 internal server error</li>
                        </ul>
                    </li>
                </ul>
            </details>
            <details>
                <summary>`DELETE` /:id</summary>
                Delete an organization by its ID. Only organization admins can delete an organization.
                <ul>
                    <li>Methods: DELETE</li>
                    <li>Authentication required: <strong>TRUE</strong></li>
                    <li>Response status codes:
                        <ul>
                            <li>204 no content</li>
                            <li>400 bad request</li>
                            <li>401 unauthorized</li>
                            <li>403 forbidden</li>
                            <li>404 not found</li>
                            <li>500 internal server error</li>
                        </ul>
                    </li>
                </ul>
            </details>
                <details>
                    <summary>/members</summary>
                    members is a nested route under organization. It manages the organizations members (users associated with the organization)
                    <ul>
                        <details>
                            <summary>`GET` /</summary>
                            Get all members for an organization
                            <ul>
                                <li>Method: GET</li>
                                <li>Authentication required: <strong>TRUE</strong></li>
                                <li>Response status codes:
                                    <ul>
                                        <li>200 ok</li>
                                        <li>400 bad request</li>
                                        <li>401 unauthorized</li>
                                        <li>500 internal server error</li>
                                    </ul>
                                </li>
                            </ul>
                        </details>
                        <details>
                            <summary>`POST` /</summary>
                            Add a new member to the organization. Only organization admins can create members.
                            <ul>
                                <li>Method: POST</li>
                                <li>Authentication required: <strong>TRUE</strong></li>
                                <li>Body params:
                                    <ul>
                                        <li>`user_id` <strong>required</strong></li>
                                    </ul>
                                </li>
                                <li>Response status codes:
                                    <ul>
                                        <li>201 created</li>
                                        <li>400 bad request</li>
                                        <li>401 unauthorized</li>
                                        <li>403 forbidden</li>
                                        <li>500 internal server error</li>
                                    </ul>
                                </li>
                            </ul>
                        </details>
                        <details>
                            <summary>`PUT` /</summary>
                            Update a member on the organization, specifically their permissions. Only organization admins can update users.
                            <ul>
                                <li>Methods: PUT</li>
                                <li>Authentication required: <strong>TRUE</strong></li>
                                <li>Body params:
                                    <ul>
                                        <li>`user_id` <strong>required</strong></li>
                                    </ul>
                                </li>
                                <li>Response status codes:
                                    <ul>
                                        <li>200 ok</li>
                                        <li>400 bad request</li>
                                        <li>401 unauthorized</li>
                                        <li>403 forbidden</li>
                                        <li>404 not found</li>
                                        <li>500 internal server error</li>
                                    </ul>
                                </li>
                            </ul>
                        </details>
                        <details>
                            <summary>`DELETE` /</summary>
                            Delete a member associated with the organization. Only organization admins can delete members.
                            <ul>
                                <li>Methods: DELETE</li>
                                <li>Authentication required: <strong>TRUE</strong></li>
                                <li>Body params:
                                    <ul>
                                        <li>`user_id` <strong>required</strong></li>
                                    </ul>
                                </li>
                                <li>Response status codes:
                                    <ul>
                                        <li>204 no content</li>
                                        <li>400 bad request</li>
                                        <li>401 unauthorized</li>
                                        <li>403 forbidden</li>
                                        <li>404 not found</li>
                                        <li>500 internal server error</li>
                                    </ul>
                                </li>
                            </ul>
                        </details>
                    </ul>
                </details>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/invoices</summary>
    Manages an the actins for the invoices resource
    <ul>
        <details>
            <summary>`GET` /</summary>
            Get all invoices. Retrieves only invoices that the user has created and/or associated with the organization.
            <ul>
                <li>Method: GET</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`POST` /</summary>
            Create a new invoice
            <ul>
                <li>Method: POST</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Body params:
                    <ul>
                        <li>`organization_id` (optional) if given, the invoice will be created under the organization if the user is associate with it. Otherwise, the invoice will be created under the users personal account by default.</li>
                    </ul>
                </li>
                <li>Response status codes:
                    <ul>
                        <li>201 created</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:id</summary>
            Get a specific invoice. Only users who created the invoice or members that are associated with an invoice's organization can view the invoice.
            <ul>
                <li>Method: GET</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>403 forbidden</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:slug</summary>
            Get a specific invoice by it's slug (UUID). Anyone with the invoice's slug (ie. /invoices/invoice_XXXX-XXX-XXXX) can view the invoice unless it is set to private.
            <ul>
                <li>Method: GET</li>
                <li>Authentication required: <strong>FALSE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>403 forbidden</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`PUT` /:id</summary>
            Update a specific invoice. Only users who created the invoice or members that are associated with an invoice's organization can update.
            <ul>
                <li>Methods: PUT</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>403 forbidden</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /:id</summary>
            Delete a specific invoice. Only users who created the invoice or members that are associated with an invoice's organization can delete.
            <ul>
                <li>Methods: DELETE</li>
                <li>Authentication required: <strong>TRUE</strong></li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>401 unauthorized</li>
                        <li>403 forbidden</li>
                        <li>404 not found</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>


## Frontend Routes
### Unauthenticated Routes
does not require a user in session store to access
<details>
    <summary>/register</summary>
    Present the user with a form to create an account on the platform. On success will redirect to the users dashboard
</details>
<details>
    <summary>/login</summary>
    Present the user with a form to authenticate their account. On success will redirect to the users dashboard
</details>
<details>
    <summary>/invoices/:slug</summary>
    Public information pertaining to an invoice and allow the recipient to pay for the invoice.
</details>

### Authenticated Routes
requires user in session store to access. The frontend application uses the returned http status codes to determine what to do next. For example, if a status code of `401 unauthorized` is returned due to the server unable to verify the authenticity of the user, then the frontend application will remove session information if it exists and prompt the user to re-log back in. If a `403 forbidden` status is returned, the server was able to verify the user, however, the user has insufficient permissions to complete the requested task.
<details>
    <summary>/</summary>
    The user's dashboard. Shows the user a snap shot of their account like invoices paid and past due along with some quick actions. 
</details>
<details>
    <summary>/account</summary>
    Present the logged in user information about their account. Allow the user to edit and update their account
    <ul>
        <details>
            <summary>/delete</summary>
            Present the user with an option to delete their account. Re authentication is required.
        </details>
    </ul>
</details>
<details>
    <summary>/organizations</summary>
    Manages the presentational component for organizations
    <ul>
        <details>
            <summary>/new</summary>
            Will present the user with form to create a new organization
        </details>
        <details>
            <summary>/:id</summary>
            Will present the user or associated member with a snap shot of the organizations info. Invoices paid, past due, etc. And other information like members.
            <ul>
                <details>
                    <summary>/invoices</summary>
                    Will present the user with all the invoices associated with the organization
                    <ul>
                        <details>
                            <summary>/:id</summary>
                            Will present the user information pertaining to that invoice associated with the organization. Users with proper permissions can edit and update on the same same route.
                        </details>
                    </ul>
                </details>
                <details>
                    <summary>/settings</summary>
                    Will present the user with a form to update the organization, like it's name or email. Only members with proper permissions will be able to edit/submit. All members can view.
                </details>
                <details>
                    <summary>/members</summary>
                    Will present the user with the organizations members
                    <ul>
                        <details>
                            <summary>/:userId</summary>
                            Will present the user with information about this member. User with proper permissions can edit and update the member (update permissions delete member)
                        </details>
                    </ul>
                </details>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/invoices</summary>
    Present the user with invoices created by them and an organization they are associated with if any
    <ul>
        <details>
            <summary>/:id</summary>
            Will present the user information pertaining to that invoice. Users with proper permissions can edit, update, or delete.
        </details>
    </ul>
</details>
