## Where the data lives

The meals live in a table called `meals` in my Supabase project. The
page reads and writes it with the publishable key, which is built to be
public: Row Level Security is off, so anyone with the key can read, add, change, and remove a meal. The project's URL and key are in `.env.local`
on my laptop and in Netlify's environment variables, never in this
repo.
