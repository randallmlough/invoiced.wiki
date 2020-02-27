# Routes

## API Routes
<details>
    <summary>/auth</summary>
    <ul>
        <details>
            <summary>`POST` /register</summary>
            <ul>
                <li>Method: POST</li>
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
            <summary>`POST` /login</summary>
            <ul>
                <li>Method: POST</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /logout</summary>
            <ul>
                <li>Method: DELETE</li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/users</summary>
    <ul>
        <details>
            <summary>`GET` /</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:id</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`PUT` /:id</summary>
            <ul>
                <li>Methods: PUT</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /:id</summary>
            <ul>
                <li>Methods: DELETE</li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/organizations</summary>
    <ul>
        <details>
            <summary>`GET` /</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`POST` /</summary>
            <ul>
                <li>Method: POST</li>
                <li>Response status codes:
                    <ul>
                        <li>201 created</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:id</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`PUT` /:id</summary>
            <ul>
                <li>Methods: PUT</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /:id</summary>
            <ul>
                <li>Methods: DELETE</li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/invoices</summary>
    <ul>
        <details>
            <summary>`GET` /</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`POST` /</summary>
            <ul>
                <li>Method: POST</li>
                <li>Response status codes:
                    <ul>
                        <li>201 created</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:id</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`PUT` /:id</summary>
            <ul>
                <li>Methods: PUT</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /:id</summary>
            <ul>
                <li>Methods: DELETE</li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>
<details>
    <summary>/members</summary>
    <ul>
        <details>
            <summary>`GET` /</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`POST` /</summary>
            <ul>
                <li>Method: POST</li>
                <li>Body params:
                    <ul>
                        <li>`user_id` <strong>required</strong></li>
                        <li>`organization_id` <strong>required</strong></li>
                    </ul>
                </li>
                <li>Response status codes:
                    <ul>
                        <li>201 created</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`GET` /:id</summary>
            <ul>
                <li>Method: GET</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`PUT` /:id</summary>
            <ul>
                <li>Methods: PUT</li>
                <li>Response status codes:
                    <ul>
                        <li>200 ok</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
        <details>
            <summary>`DELETE` /:id</summary>
            <ul>
                <li>Methods: DELETE</li>
                <li>Response status codes:
                    <ul>
                        <li>204 no content</li>
                        <li>400 bad request</li>
                        <li>500 internal server error</li>
                    </ul>
                </li>
            </ul>
        </details>
    </ul>
</details>